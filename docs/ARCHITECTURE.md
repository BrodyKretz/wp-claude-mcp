# Architecture

How wp-claude-mcp plugs into WordPress, and what happens when an AI app runs one of its actions.

## The layers

```
┌──────────────────────────────────────────────────────────────┐
│ 1. AI APP (Claude Code, Claude Desktop, Cursor, ...)         │
│    Talks MCP over stdio to a local connector process         │
└───────────────────────────┬──────────────────────────────────┘
                            │ stdio
                            ▼
┌──────────────────────────────────────────────────────────────┐
│ 2. CONNECTOR  @automattic/mcp-wordpress-remote (via npx)     │
│    Forwards MCP messages over HTTPS, signing in with an      │
│    application password (HTTP Basic auth)                    │
└───────────────────────────┬──────────────────────────────────┘
                            │ POST /?rest_route=/mcp/mcp-adapter-default-server
                            ▼
┌──────────────────────────────────────────────────────────────┐
│ 3. MCP ADAPTER  (plugin from wordpress.org)                  │
│    Serves three tools: discover, get-ability-info, execute   │
│    Only shows abilities marked public for MCP (see below)    │
└───────────────────────────┬──────────────────────────────────┘
                            │ in-process call
                            ▼
┌──────────────────────────────────────────────────────────────┐
│ 4. ABILITIES API  (WordPress core, 6.9+)                     │
│    Validates input against input_schema                      │
│    Runs permission_callback, then execute_callback           │
│    Validates the result against output_schema                │
└───────────────────────────┬──────────────────────────────────┘
                            │ PHP callbacks
                            ▼
┌──────────────────────────────────────────────────────────────┐
│ 5. THIS PLUGIN  (wp-claude-mcp.php)                          │
│    21 abilities that call core APIs (wp_insert_post,         │
│    wp_update_custom_css_post, update_option, ...)            │
└──────────────────────────────────────────────────────────────┘
```

## What the AI app sees

The adapter's default server doesn't create one MCP tool per ability. It gives the AI app three tools:

| Tool | What it does |
|---|---|
| `mcp-adapter-discover-abilities` | Lists every ability the AI is allowed to see, with its name and description |
| `mcp-adapter-get-ability-info` | Returns one ability's input schema, output schema and meta (including its annotations) |
| `mcp-adapter-execute-ability` | Runs an ability: `{"ability_name": "editorial/list-posts", "parameters": {...}}` |

`parameters` is required and must be an object. For an ability with no required input, send `{}`.

## How an ability is exposed

Each ability's `meta` decides whether the adapter shows it:

```php
'meta' => array(
    'annotations' => array( 'readonly' => true, 'destructive' => false, 'idempotent' => true ),
    'mcp'         => array( 'public' => true ),
),
```

- The adapter (0.6 and later) shows an ability when `meta.mcp.public` is true, or when core's `meta.public` is true and `mcp.public` isn't set. `'mcp' => array( 'public' => false )` hides it even if `public` is true. Hidden abilities are still registered and callable from PHP; the AI just never sees them.
- Visible doesn't mean anyone can run it. Every call still goes through the ability's `permission_callback` as the signed-in user.
- `annotations` uses core's keys: `readonly`, `destructive` and `idempotent`. On the default server the AI sees them through `mcp-adapter-get-ability-info`. They only become the MCP hints `readOnlyHint`, `destructiveHint` and `idempotentHint` on a custom server that serves each ability as its own tool. Every call on the default server goes through `mcp-adapter-execute-ability`, whose hints are always readOnlyHint false, destructiveHint true and idempotentHint false.
- "Destructive" uses the MCP meaning: anything that can change or remove existing content. Updates count, not only deletes.

The plugin builds this block with `ed_mcp_meta( 'read' | 'create' | 'update' | 'delete' )`.

## Input rules

- Every input schema with properties sets `additionalProperties: false`. A parameter the ability doesn't support, like a `date` or `categories` that an AI invents, fails with an error instead of being silently ignored.
- Status values are enums. `list-posts` accepts only `any`, `publish`, `future`, `draft`, `pending`, `private` and `trash`. This is a security check as much as validation: when `WP_Query` gets a status it doesn't recognize, it drops its status filter and, with it, the private-post permission check.
- Create and update only accept `publish`, `draft`, `pending` and `private`. There's no date input, so scheduling isn't offered. Both return the resulting `status`, so the AI can report what actually happened.

## Permissions

Checks follow what wp-admin and the REST API do:

- **Actions on one post or page** use WordPress's per-object capabilities (`edit_post`, `delete_post` with the ID). An Author can edit and trash their own posts but not anyone else's, and a Contributor can't touch published posts. If the ID doesn't exist, the check falls back to the general capability, so the action can return a helpful "not found" error.
- **Publishing or making content private** also needs `publish_posts` or `publish_pages`, whether it happens on create or on update. A Contributor can save drafts but can't publish them.
- **Lists** use `WP_Query`'s `perm => readable`, so other people's private posts stay hidden from users who can't read them. `any` is expanded into an explicit list of statuses, because `WP_Query` skips that filter for `any`.
- **Comments** default to approved and pending. Spam and trash, where hostile text collects, only come back when asked for.
- **Custom CSS** needs `edit_theme_options` and `edit_css`. `edit_css` alone maps to `unfiltered_html`, which Editors have on single-site installs, but WordPress's own CSS editors (the Customizer, and Styles in the Site Editor) also need `edit_theme_options`.
- **The footer script** is printed unescaped on every page, so changing it needs `edit_theme_options` and `unfiltered_html`. On multisite, only super admins have `unfiltered_html`. When `DISALLOW_UNFILTERED_HTML` is set, nobody can change it, and the plugin also stops printing any script that was stored earlier. `get-footer-js` reports this as `is_printed: false`, so the AI doesn't describe a switched-off script as live.

Core runs `permission_callback` after input validation and passes it the input, so callbacks can safely read `$input['id']`.

## Saving content

- Titles go through `wp_strip_all_tags()` after `wp_pre_kses_less_than()` escapes any lone `<`. Without that step, `strip_tags()` treats "<$50" as the start of a tag and drops the rest of the title. Excerpts and content go through `wp_kses_post()`, even for administrators.
- `wp_insert_post()` and `wp_update_post()` expect slashed data and unslash it before saving, so the plugin passes everything through `wp_slash()` first. Without that, every backslash is lost: `C:\Users` turns into `C:Users`, and block markup like `{"content":"\u003cb\u003e"}` breaks.
- `delete-post` only ever moves posts to the trash. When a site sets `EMPTY_TRASH_DAYS` to 0, `wp_trash_post()` deletes permanently, so the plugin refuses instead, as the REST API does.
- `update-settings` checks the timezone against PHP's list before saving, because `sanitize_option()` silently keeps the old value for one it doesn't know. It also refuses `Etc/GMT+N` names, whose sign is inverted (`Etc/GMT+5` is UTC-5).

## Why the footer script is its own action

`wp_kses_post()` strips `<script>`, `<style>`, `<iframe>` and event-handler attributes like `onclick` from post content. That's the right default, but it means the AI can't add behavior to a page through its content.

`set-footer-js` stores the script in the `mcp_footer_js` option instead, and the plugin prints it on every page through the `wp_footer` hook. The AI gets one clear place to read and write site-wide JavaScript, and the post content filter stays intact.

## When abilities get registered

The Abilities API builds its registry the first time something asks for it, for example an MCP request. That has to happen after `init`. At that point WordPress fires:

1. `wp_abilities_api_categories_init`: register categories here.
2. `wp_abilities_api_init`: register abilities here.

Registering on any other hook fails. Each ability also needs a `category` that's already registered, or registration fails too. This plugin registers the `editorial` category.

## A full call, step by step

1. The AI app calls `mcp-adapter-execute-ability` with `{"ability_name": "editorial/update-post", "parameters": {"id": 142, "title": "New title"}}`.
2. The connector forwards it to the adapter's endpoint, signed in with the application password.
3. WordPress signs in the user that the application password belongs to.
4. The adapter finds `editorial/update-post` and checks that it's public over MCP.
5. The Abilities API validates `parameters` against the input schema: `id` is required and must be a positive integer, and no other keys are allowed besides title, content, excerpt and status.
6. The Abilities API runs the permission callback: can this user `edit_post` 142? If the change also sets `status: publish`, can they `publish_posts`?
7. The execute callback checks that 142 is a post, strips tags from the title and calls `wp_update_post( wp_slash( ... ) )`.
8. The Abilities API validates the result against the output schema, and the adapter sends it back to the AI app.

If any step fails, the AI app gets an error. Errors from this plugin end with a `Suggestion:` that tells the AI what to try next.
