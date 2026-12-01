# wp-claude-mcp

Let an AI assistant like Claude or Cursor write and edit your WordPress site. It connects over [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) and can only do what the WordPress user you connect it as is already allowed to do.

It's a single WordPress plugin. It adds 21 actions (posts, pages, site settings, custom CSS, a footer script and more) on top of the official [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin. Your AI app talks straight to your site. No third-party service sits in between.

> **Want your AI to walk you through setup?** Copy the prompt in [SETUP_PROMPT.md](SETUP_PROMPT.md) into your AI assistant. It goes one step at a time and knows the common fixes.

## Contents

- [Before you start](#before-you-start)
- [Setup](#setup)
- [What the AI can do](#what-the-ai-can-do)
- [Safety](#safety)
- [Limits](#limits)
- [Troubleshooting](#troubleshooting)
- [Updating](#updating)
- [How it works](#how-it-works)
- [Adding your own actions](#adding-your-own-actions)
- [Upgrading from 1.2](#upgrading-from-12)

## Before you start

You need:

- A self-hosted WordPress site running **WordPress 6.9 or newer** on **PHP 7.4 or newer**, served over **HTTPS**. You can see your WordPress version under **Dashboard → Updates**.
- An **administrator** login, so you can install plugins.
- An AI app that can run a local MCP server, such as **Claude Code**, **Claude Desktop** or **Cursor**, signed in to **your own account**. The app bills AI usage to whatever account it's signed in to: your own Claude plan, or your own API key in apps that accept one. This plugin never uses or stores an AI key, so if someone else set it up for you, your usage is billed to you, not to them.
- **Node.js 22 or newer** on the computer that runs your AI app. Check with `node --version`, and install the LTS version from [nodejs.org](https://nodejs.org) if it's missing or older.

This won't work with:

- **Claude in a web browser or the phone apps.** They can't run the local connector this setup uses, and they normally can't sign in with a WordPress application password.
- **Sites hosted on WordPress.com.** WordPress.com has its own MCP connection, which is the easier route there. This plugin hasn't been tested on WordPress.com.

## Setup

Takes about 10 minutes. Upgrading from version 1.2? Do [Upgrading from 1.2](#upgrading-from-12) first.

### 1. Install the MCP Adapter plugin

In WP Admin, go to **Plugins → Add Plugin** and search for **MCP Adapter**. Install the one by **WordPress.org**, then click **Activate**.

### 2. Install this plugin

1. At the top of this project's GitHub page, click the green **Code** button, then **Download ZIP**. Leave the ZIP as it is; don't unzip it.
2. In WP Admin, go to **Plugins → Add Plugin → Upload Plugin**. Choose the ZIP, click **Install Now**, then **Activate**.

On a Mac, Safari may unzip downloads by itself. If you end up with a `wp-claude-mcp-main` folder instead of a `.zip` file, right-click the folder, choose **Compress**, and upload the new `.zip`. Afterwards, delete both from Downloads so a future download keeps the same name.

It appears in your plugin list as **Editorial Abilities for MCP**. If WordPress says a required plugin is missing, finish step 1 first.

### 3. Create an application password

An application password lets your AI app sign in without your real password, and you can revoke it at any time.

1. Decide which WordPress user the AI will act as. It gets exactly that user's permissions (see [What the AI can do](#what-the-ai-can-do)). An Administrator can do everything. A separate Editor account is safer if the AI only needs to work on posts and pages.
2. Log in as that user and open your profile: **Users → Profile** for an administrator, or just **Profile** in the left menu for other users. Scroll down to **Application Passwords**.
3. Enter a name like `AI assistant` and click **Add Application Password**.
4. Copy the password right away, because WordPress only shows it once. It looks like `abcd EFGH 1234 ijkl MNOP 5678`. The spaces are fine.

Don't paste the password into a chat with your AI. Put it straight into the config in step 4.

### 4. Connect your AI app

Every app uses the same three settings:

| Setting | Value |
|---|---|
| `WP_API_URL` | `https://YOUR-SITE.example/?rest_route=/mcp/mcp-adapter-default-server` |
| `WP_API_USERNAME` | The WordPress username (or email) from step 3 |
| `WP_API_PASSWORD` | The application password from step 3 |

Replace `YOUR-SITE.example` with your site's address, for example `www.mybakery.example`. The `?rest_route=` form works on every site. If your permalinks aren't set to Plain, `https://YOUR-SITE.example/wp-json/mcp/mcp-adapter-default-server` works too.

**Claude Code.** Run this in a terminal on a Mac or Linux, not inside a Claude chat, with your values filled in:

```bash
claude mcp add wordpress --scope user \
  -e WP_API_URL='https://YOUR-SITE.example/?rest_route=/mcp/mcp-adapter-default-server' \
  -e WP_API_USERNAME='your-username' \
  -e WP_API_PASSWORD='abcd EFGH 1234 ijkl MNOP 5678' \
  -- npx -y @automattic/mcp-wordpress-remote@latest
```

On Windows, open **Command Prompt** and run it as one line, with double quotes:

```bat
claude mcp add wordpress --scope user -e WP_API_URL="https://YOUR-SITE.example/?rest_route=/mcp/mcp-adapter-default-server" -e WP_API_USERNAME="your-username" -e WP_API_PASSWORD="abcd EFGH 1234 ijkl MNOP 5678" -- npx -y @automattic/mcp-wordpress-remote@latest
```

`--scope user` makes the site available in every project. Leave it off to connect only the current folder. Start a new Claude Code session afterwards.

**Claude Desktop.** Open **Settings → Developer → Edit Config**. That opens `claude_desktop_config.json`, which lives in `~/Library/Application Support/Claude/` on a Mac, `%APPDATA%\Claude\` on Windows, and `~/.config/Claude/` on Linux. Add the settings below, save, then fully quit and reopen Claude Desktop.

```json
{
  "mcpServers": {
    "wordpress": {
      "command": "npx",
      "args": ["-y", "@automattic/mcp-wordpress-remote@latest"],
      "env": {
        "WP_API_URL": "https://YOUR-SITE.example/?rest_route=/mcp/mcp-adapter-default-server",
        "WP_API_USERNAME": "your-username",
        "WP_API_PASSWORD": "abcd EFGH 1234 ijkl MNOP 5678"
      }
    }
  }
}
```

- If the file is empty, paste the whole block.
- If it already has an `"mcpServers"` section, add only the `"wordpress": { ... }` entry inside it.
- If it has other settings but no `"mcpServers"`, add `"mcpServers"` as another top-level entry, next to the existing ones.

**Cursor.** Use the same JSON as Claude Desktop, in `~/.cursor/mcp.json` for every project or `.cursor/mcp.json` for one project.

**Other MCP apps.** Use the command `npx`, the arguments `-y @automattic/mcp-wordpress-remote@latest`, and the three settings above as environment variables.

### 5. Check that it works

Restart your AI app and ask:

> Use the WordPress tools to list my 5 most recent posts.

It should use a tool called `mcp-adapter-discover-abilities` or `mcp-adapter-execute-ability` and show your posts. If it doesn't, see [Troubleshooting](#troubleshooting).

A "Connected" label in your app (or in `claude mcp list`) only means the connector started. It shows even when the password is wrong. Only a real request like the one above proves everything works.

## What the AI can do

Every action checks the connected user's WordPress capabilities, listed in the **Needs** column.

| Action | What it does | Needs |
|---|---|---|
| `editorial/list-posts` | List posts, filtered by status or search | `edit_posts` |
| `editorial/get-post` | Read one post's full content | Permission to edit that post |
| `editorial/create-post` | Create a post (a draft unless told otherwise) | `edit_posts`, plus `publish_posts` to publish or make it private |
| `editorial/update-post` | Change a post's title, content, excerpt or status | Permission to edit that post, plus `publish_posts` to publish or make it private |
| `editorial/delete-post` | Move a post to the trash. Refuses if the site's trash is turned off, so nothing is deleted for good | Permission to delete that post |
| `editorial/list-pages` | List pages | `edit_pages` |
| `editorial/get-page` | Read one page's full content | Permission to edit that page |
| `editorial/create-page` | Create a page (a draft unless told otherwise) | `edit_pages`, plus `publish_pages` to publish or make it private |
| `editorial/update-page` | Change a page's title, content, status or slug | Permission to edit that page, plus `publish_pages` to publish or make it private |
| `editorial/list-media` | Search the media library | `upload_files` |
| `editorial/get-settings` | Read the site title, tagline, timezone and a few other settings | `manage_options` |
| `editorial/update-settings` | Change the site title, tagline, posts per page or timezone | `manage_options` |
| `editorial/get-custom-css` | Read the Additional CSS saved in the Customizer | `edit_theme_options` and `edit_css` |
| `editorial/set-custom-css` | Replace the Customizer's Additional CSS | `edit_theme_options` and `edit_css` |
| `editorial/get-footer-js` | Read the site-wide footer script | `edit_theme_options` |
| `editorial/set-footer-js` | Replace the footer script, which runs on every page | `edit_theme_options` and `unfiltered_html` |
| `editorial/list-categories` | List categories | `edit_posts` |
| `editorial/list-tags` | List tags | `edit_posts` |
| `editorial/list-menus` | List classic navigation menus | `edit_theme_options` |
| `editorial/get-theme-info` | Show the active theme | `switch_themes` |
| `editorial/list-comments` | List comments (approved and pending unless asked for spam or trash) | `moderate_comments` |

What that means for each built-in role:

- **Administrator:** everything, unless `wp-config.php` sets `DISALLOW_UNFILTERED_HTML`. That blocks the CSS actions and changing the footer script for every user, and a footer script saved earlier stops running (the AI can still read it).
- **Editor:** all posts and pages, media, categories, tags and comments. No settings, CSS, footer script, menus or theme info.
- **Author:** their own posts, including publishing them, plus media, categories and tags. In lists they also see the titles of other people's published, draft, pending and scheduled posts (not private ones), but they can't open or change those posts, and can't work on pages.
- **Contributor:** writes drafts of their own posts and submits them for review, but can't publish. Can see post lists, categories and tags.

On a multisite network, only super admins can use the CSS actions or change the footer script.

On WordPress 7.1 and newer, the AI also sees three read-only actions built into WordPress: `core/get-site-info` and `core/get-environment-info` for administrators (site info includes the admin email address), and `core/get-user-info` for the connected user's own profile.

## Safety

- **Your AI app can't tell a read from a delete.** Every action runs through one adapter tool, `mcp-adapter-execute-ability`, and AI apps ask permission per tool. If you choose "always allow" for that tool, every action runs without asking, including deletes, settings changes and the footer script.
- **Comments and other people's posts can contain instructions aimed at your AI.** Visitors write comments, and other users write their own posts. Don't let the AI act unattended while it reads them, and check any settings, CSS or footer-script change it proposes.
- **Connect the least powerful user that can do the job.** Settings, CSS and scripts need an Administrator. Posts and pages only need an Editor.
- **The footer script runs in every visitor's browser.** Check what the AI puts there before you approve it.
- **The connector updates itself.** `@automattic/mcp-wordpress-remote@latest` downloads the newest version each time your AI app starts, and it holds your application password. That's how the MCP Adapter's own docs set it up. To update only when you choose, replace `@latest` with a version number such as `@0.5.5`.
- **Revoke the application password when you're done**, or as soon as you think it leaked. It's under **Application Passwords** on the same profile page where you created it.

## Limits

- Media is read-only. The AI can find existing images but can't upload new ones.
- Posts and pages go through WordPress's content filter (`wp_kses_post`) even for administrators. `<script>`, `<style>`, `<iframe>`, `<form>` and `<input>` tags and `onclick`-style attributes are stripped, but the text inside a stripped tag stays, so script code would show up on the page as plain text. Use `set-footer-js` for scripts and `set-custom-css` for styles.
- HTML tags are removed from titles. A lone `<`, as in "Gifts under <$50", is kept.
- The AI can't schedule posts for later, assign categories or tags, edit menus, switch themes or manage plugins.
- On block themes such as Twenty Twenty-Five, the CSS under **Appearance → Editor → Styles → ⋮ (More) → Additional CSS** is stored separately, and the AI can't read or change it. CSS the AI sets still loads on every page. To see or remove it, open `/wp-admin/customize.php` on your site and choose **Additional CSS**.
- On block themes, the header navigation lives in the Site Editor, so `list-menus` won't show it.
- There's one footer script for the whole site, and the AI replaces all of it each time. A careful AI reads it first and edits from there.

## Troubleshooting

| Problem | What to do |
|---|---|
| WordPress won't activate the plugin because a required plugin is missing | Install and activate **MCP Adapter** first (step 1). |
| The Application Passwords section says the feature requires HTTPS | Your site isn't on HTTPS. For a local test site without HTTPS, add `define( 'WP_ENVIRONMENT_TYPE', 'local' );` to `wp-config.php`. |
| There's no Application Passwords section at all | A security plugin (Wordfence, Solid Security and others) or custom code has turned application passwords off, for the whole site or for that user. |
| 401 with "Sorry, you are not allowed to do that." (`rest_forbidden`) | Check the username, and make sure you used the application password, not your normal login password. If both are right, your server may be dropping the `Authorization` header. On Apache, put `RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]` right after `RewriteEngine On` in `.htaccess`, or ask your host. |
| 404, `rest_no_route`, or "Unexpected content type: text/html" | `WP_API_URL` doesn't point at the MCP endpoint. Use the `?rest_route=` form exactly as shown. Also check that MCP Adapter is active and WordPress is 6.9 or newer. Some security plugins block the REST API. |
| The AI has no WordPress tools, says the connection failed, or gets an error on its first WordPress request, even though the app shows "Connected" | Almost always the URL, username or application password. Recheck all three, and ask the AI to show you the exact error text: 401 means the username or password is wrong, and 404 or "Unexpected content type" means the URL is wrong (see the rows above). Claude Desktop also writes the connector's log to `~/Library/Logs/Claude/mcp-server-wordpress.log` on a Mac and to `%APPDATA%\Claude\logs\` on Windows. |
| `spawn npx ENOENT`, or the server never starts | Node.js isn't installed, or your AI app can't find it. Install Node.js 22+ and restart the app. If Claude Desktop or Cursor on a Mac or Linux still can't find it, add a `PATH` entry to the `"env"` block with the folder part of what `which node` prints, leaving off the final `/node`. For `/opt/homebrew/bin/node` that's `"PATH": "/opt/homebrew/bin:/usr/bin:/bin"`. If it still fails on Windows, try `"command": "cmd"` with `"args": ["/c", "npx", "-y", "@automattic/mcp-wordpress-remote@latest"]`. |
| `claude mcp add` says the server already exists | Remove the old one with `claude mcp remove wordpress`, then run the add command again. |
| The AI sees the three adapter tools but no `editorial/...` actions | **Editorial Abilities for MCP** isn't active. |
| "Permission denied" | The connected user's role can't do that action. See [What the AI can do](#what-the-ai-can-do). For the CSS and footer-script actions, the cause can also be `DISALLOW_UNFILTERED_HTML`, or a multisite user who isn't a super admin. |

## Updating

GitHub ZIP installs don't show update notices. To update:

1. Download the ZIP again the same way (**Code → Download ZIP**). Don't use a ZIP from the Releases or Tags page: its folder has a different name, so WordPress would install a second copy instead of replacing this one. On a Mac, first delete any old `wp-claude-mcp-main` folder or ZIP from Downloads, so the new one keeps that exact name.
2. Go to **Plugins → Add Plugin → Upload Plugin** and upload it. WordPress asks whether to replace the installed version. Click **Replace current with uploaded**.

If WordPress says "Plugin installed successfully" instead of asking to replace, it installed a second copy. Delete the inactive copy from the Plugins list and try again.

To hear about new versions, use **Watch → Custom → Releases** on the GitHub page.

## How it works

```
AI app ──stdio──▶ mcp-wordpress-remote ──HTTPS + application password──▶ MCP Adapter ──▶ Abilities API ──▶ this plugin
(Claude, Cursor)   (runs via npx)                                         (plugin)         (WordPress core)
```

The MCP Adapter gives your AI app three tools: one lists the available actions, one describes an action, and one runs it. This plugin registers its 21 actions with WordPress's Abilities API and marks them as available over MCP. Before an action runs, WordPress checks its input against a JSON Schema and then checks the user's permissions.

[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) has the details.

## Adding your own actions

Register an ability on the `wp_abilities_api_init` hook, and mark it public for MCP in its `meta`:

```php
add_action( 'wp_abilities_api_init', function() {
    wp_register_ability( 'mysite/word-count', array(
        'label'        => 'Word Count',
        'description'  => 'Counts the words in a post.',
        'category'     => 'editorial',
        'input_schema' => array(
            'type'       => 'object',
            'required'   => array( 'id' ),
            'properties' => array(
                'id' => array( 'type' => 'integer', 'minimum' => 1 ),
            ),
        ),
        'output_schema' => array(
            'type'       => 'object',
            'properties' => array( 'words' => array( 'type' => 'integer' ) ),
        ),
        'permission_callback' => function( $input ) {
            return current_user_can( 'edit_post', $input['id'] ?? 0 );
        },
        'execute_callback' => function( $input ) {
            $post = get_post( $input['id'] );
            return array( 'words' => $post ? str_word_count( wp_strip_all_tags( $post->post_content ) ) : 0 );
        },
        'meta' => array(
            'annotations' => array( 'readonly' => true, 'destructive' => false, 'idempotent' => true ),
            'mcp'         => array( 'public' => true ),
        ),
    ) );
} );
```

- Abilities must be registered on `wp_abilities_api_init`, and categories on `wp_abilities_api_categories_init`. On any other hook they won't show up.
- `category` is required. You can reuse `editorial`, which this plugin registers, or register your own.
- The AI sees an ability when `meta.mcp.public` is true, or when core's `meta.public` is true and `mcp.public` isn't set. On WordPress 7.1+, `public` also exposes the ability in the REST API. To keep a public ability away from the AI, set `'mcp' => array( 'public' => false )`.
- `permission_callback` receives the input, so you can check permission for the specific post or page.

## Upgrading from 1.2

Version 1.2 came as two plugins, **Editorial Abilities for MCP** and **Enable MCP Abilities**. Deactivate and delete both before you install this one, because the old and new plugin can't be active at the same time. If both versions are already listed, the old one is the row marked **Version 1.2.0**. The footer script is stored in the database, so it carries over.

## Credits

- [Model Context Protocol](https://modelcontextprotocol.io/), the open standard AI apps use to talk to tools.
- The [MCP Adapter](https://wordpress.org/plugins/mcp-adapter/) plugin, which serves WordPress abilities over MCP and handles sign-in and transport.
- WordPress's Abilities API (in core since 6.9), which registers, validates and permission-checks each action.
- [`@automattic/mcp-wordpress-remote`](https://www.npmjs.com/package/@automattic/mcp-wordpress-remote), the connector that links local AI apps to the adapter.

## License

MIT. See [LICENSE](LICENSE).

Issues and pull requests are welcome. Please keep the plugin a single file with no dependencies.
