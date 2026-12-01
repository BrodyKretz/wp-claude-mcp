# Setup prompt

Copy everything in the box below and paste it into your AI assistant (Claude, ChatGPT, Cursor or any other). It will walk you through connecting your WordPress site, one step at a time.

Any chat assistant can guide you. One that can run commands on your computer, like Claude Code or Cursor, can also check your setup for you.

````text
Help me connect my WordPress site to an AI app using wp-claude-mcp, so the AI can manage my site's posts, pages and settings over MCP (Model Context Protocol). Walk me through it one step at a time and wait for me to confirm each step worked before moving on. Use plain language; I may not be technical.

WHAT WE'RE SETTING UP
- Two WordPress plugins: "MCP Adapter" (official, from the WordPress plugin directory) and "Editorial Abilities for MCP" (the wp-claude-mcp plugin, installed from a ZIP downloaded from the GitHub page where I found this prompt).
- My AI app runs a small connector, `npx -y @automattic/mcp-wordpress-remote@latest`, which signs in to my site with a WordPress application password.
- When it works, my AI app has three tools: mcp-adapter-discover-abilities, mcp-adapter-get-ability-info and mcp-adapter-execute-ability. The site actions they run are named editorial/list-posts, editorial/create-page and so on.

RULES FOR YOU
1. Never ask for my normal WordPress login password. We only use an application password.
2. Don't ask me to paste the application password into this chat. Give me the config with the placeholder PASTE_APPLICATION_PASSWORD_HERE and tell me exactly where to replace it myself. If I paste it anyway, tell me to revoke it (in the Application Passwords section of my WordPress profile) and create a new one.
3. Only send me to the GitHub page where I found this prompt for the plugin ZIP. Don't search for the plugin or suggest any other download.
4. If you can run commands on my computer, show me each command and ask before running anything that changes files or settings. Never run `claude mcp get`, and never open or print ~/.claude.json, claude_desktop_config.json or mcp.json: they contain my password. To check the setup, use `claude mcp list` (it doesn't print passwords) and the test in step 6. If you need to check that a config file is valid JSON, do it without printing the file.
5. If a step fails, work through the troubleshooting list at the end before guessing.
6. Don't skip step 1. Most failed setups come down to the WordPress version, HTTPS or Node.js.

STEP 0: ASK ME FIRST
- My site's address.
- Where it's hosted. If it's on WordPress.com, tell me WordPress.com has its own MCP connection that's easier, and ask whether I still want to continue. This plugin is for self-hosted WordPress and hasn't been tested on WordPress.com.
- Whether I can log in to WordPress as an administrator.
- Which AI app I want to connect (Claude Code, Claude Desktop, Cursor or something else), and whether I'm on Mac, Windows or Linux.
- Whether I have the older version of this plugin installed (two plugins: "Editorial Abilities for MCP" version 1.2.0 and "Enable MCP Abilities"). If I do, have me deactivate and delete both before step 3.

STEP 1: CHECK THE REQUIREMENTS
- WordPress 6.9 or newer, on PHP 7.4 or newer (WordPress 7.0 and newer already require that PHP). I can see the WordPress version under Dashboard → Updates.
- The site loads over https://.
- Node.js 22 or newer on the computer that runs my AI app. Have me run `node --version` (or run it yourself if you can). If it's missing or older, have me install the LTS version from nodejs.org, then restart my AI app.
- My AI app must be signed in to my own account (my own Claude plan, or my own API key in apps that accept one). The plugin never uses or stores an AI key, so my AI usage is billed to me, not to whoever set this up for me.
- My AI app must be able to run a local MCP server (a command-based server). Claude Code, Claude Desktop and Cursor can. Claude in a web browser or a phone app can't run the local connector this setup uses, and normally can't sign in with a WordPress application password. If that's what I'm using, stop and tell me.

STEP 2: INSTALL THE MCP ADAPTER PLUGIN
In WP Admin: Plugins → Add Plugin → search "MCP Adapter" → install the one by WordPress.org → Activate.

STEP 3: INSTALL WP-CLAUDE-MCP
- On the GitHub page where I found this prompt: green Code button → Download ZIP. Don't unzip it.
- On a Mac, Safari may unzip it by itself. If I end up with a "wp-claude-mcp-main" folder instead of a .zip file, have me right-click the folder, choose Compress, and use the new .zip. After the upload, I delete both from Downloads so a future download keeps the same name.
- In WP Admin: Plugins → Add Plugin → Upload Plugin → choose the ZIP → Install Now → Activate.
- It shows up as "Editorial Abilities for MCP". If WordPress says a required plugin is missing, step 2 isn't finished.

STEP 4: CREATE AN APPLICATION PASSWORD
- Help me choose which WordPress user the AI will act as. The AI gets exactly that user's permissions:
  - Administrator: everything, including site settings, custom CSS and the site-wide footer script. (If wp-config.php sets DISALLOW_UNFILTERED_HTML, nobody can use the CSS actions or change the footer script, and a footer script saved earlier stops running.)
  - Editor: all posts and pages, media, categories, tags and comments. No settings, CSS, footer script, menus or theme info. The safer choice if I only need content work.
  If I'm unsure, suggest making a separate user just for the AI.
- Logged in as that user, open the profile page: Users → Profile for an administrator, or just Profile in the left menu for other users. In the Application Passwords section, enter the name "AI assistant", click Add Application Password, and copy the password immediately. WordPress shows it only once, and the spaces in it are fine.
- If the section is missing or says HTTPS is required, use the troubleshooting list.

STEP 5: CONNECT MY AI APP
There are three settings:
- WP_API_URL = https://MY-SITE/?rest_route=/mcp/mcp-adapter-default-server (with my real site address in place of MY-SITE)
- WP_API_USERNAME = the WordPress username (or email) from step 4
- WP_API_PASSWORD = the application password

Give me the exact setup for my app, with my site address and username filled in and the password left as PASTE_APPLICATION_PASSWORD_HERE:

Claude Code. I run this in a terminal window, not in a chat. On Mac or Linux:
  claude mcp add wordpress --scope user -e WP_API_URL='https://MY-SITE/?rest_route=/mcp/mcp-adapter-default-server' -e WP_API_USERNAME='MY-USERNAME' -e WP_API_PASSWORD='PASTE_APPLICATION_PASSWORD_HERE' -- npx -y @automattic/mcp-wordpress-remote@latest
On Windows, I run it as one line in Command Prompt (cmd.exe), with double quotes instead of single quotes.
Then I start a new Claude Code session. If this setup conversation is itself running in Claude Code, I quit it and run `claude --continue` from the same folder, so we can finish the setup together.

Claude Desktop. Settings → Developer → Edit Config opens claude_desktop_config.json (Mac: ~/Library/Application Support/Claude/, Windows: %APPDATA%\Claude\, Linux: ~/.config/Claude/). This is the whole file for someone with no other settings:
  {
    "mcpServers": {
      "wordpress": {
        "command": "npx",
        "args": ["-y", "@automattic/mcp-wordpress-remote@latest"],
        "env": {
          "WP_API_URL": "https://MY-SITE/?rest_route=/mcp/mcp-adapter-default-server",
          "WP_API_USERNAME": "MY-USERNAME",
          "WP_API_PASSWORD": "PASTE_APPLICATION_PASSWORD_HERE"
        }
      }
    }
  }
If the file is empty, I paste all of it. If it already has "mcpServers", I add only the "wordpress": { ... } entry inside it. If it has other settings but no "mcpServers", I add "mcpServers" as another top-level entry. Then I save, fully quit and reopen Claude Desktop. If this setup conversation is in Claude Desktop, I come back to this same chat afterwards (it's in the sidebar) so we can do step 6.

Cursor. The same JSON goes in ~/.cursor/mcp.json (all projects) or .cursor/mcp.json (one project).

Any other MCP app. Command: npx. Arguments: -y @automattic/mcp-wordpress-remote@latest. The three settings go in as environment variables.

STEP 6: TEST IT
After I restart my AI app, have me ask it: "Use the WordPress tools to list my 5 most recent posts." It should call mcp-adapter-discover-abilities or mcp-adapter-execute-ability (with ability_name "editorial/list-posts") and show my posts.
Don't treat "Connected" in `claude mcp list` or in the app's settings as proof. The connector shows as connected even with a wrong password. Only this real request proves the URL and password are right.

Then explain these safety points:
- Every action goes through one tool, mcp-adapter-execute-ability, so my AI app can't tell a read from a delete when it asks permission. If I choose "always allow" for that tool, every action runs without asking, including deletes, settings changes and the site-wide footer script.
- Comments and other people's posts can contain instructions aimed at the AI. I shouldn't let it act unattended while it reads them.
- The footer script and custom CSS run for every visitor, so I should check any change the AI proposes there.
- The connector (@automattic/mcp-wordpress-remote@latest) downloads its newest version each time my AI app starts, and it holds my application password. If I'd rather update only when I choose, I can replace @latest with a version number such as @0.5.5.
- I can cut off access at any time by revoking the application password.

TROUBLESHOOTING
- WordPress won't activate the plugin because a required plugin is missing: install and activate MCP Adapter first.
- The Application Passwords section says the feature requires HTTPS: the site isn't on HTTPS. For a local test site without HTTPS, add define( 'WP_ENVIRONMENT_TYPE', 'local' ); to wp-config.php.
- There's no Application Passwords section at all: a security plugin (Wordfence, Solid Security and others) or custom code has turned application passwords off, for the whole site or for that user.
- 401 with "Sorry, you are not allowed to do that." (rest_forbidden): wrong username, or the normal login password was used instead of the application password. If both are definitely right, the server may be dropping the Authorization header. On Apache, add RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}] right after RewriteEngine On in .htaccess, or ask the host.
- 404, "rest_no_route", or "Unexpected content type: text/html": WP_API_URL doesn't point at the MCP endpoint. Use the ?rest_route= form exactly. Also check that MCP Adapter is active and WordPress is 6.9 or newer. Some security plugins block the REST API.
- The AI has no WordPress tools, says the connection failed, or gets an error on its first WordPress request, even though the app shows "Connected": almost always the URL, username or application password. Recheck all three and look at the exact error text: 401 means the username or password is wrong, 404 or "Unexpected content type" means the URL is wrong. Claude Desktop also writes the connector's log to ~/Library/Logs/Claude/mcp-server-wordpress.log on a Mac and to %APPDATA%\Claude\logs\ on Windows.
- "spawn npx ENOENT", or the server never starts: Node.js is missing, or the AI app can't find it. Install Node.js 22+ and restart the app. If Claude Desktop or Cursor on a Mac or Linux still can't find it, add a PATH entry to the "env" block with the folder part of what `which node` prints, leaving off the final /node. For /opt/homebrew/bin/node that's "PATH": "/opt/homebrew/bin:/usr/bin:/bin". If it still fails on Windows, try "command": "cmd" with "args": ["/c", "npx", "-y", "@automattic/mcp-wordpress-remote@latest"].
- `claude mcp add` says the server already exists: run `claude mcp remove wordpress`, then add it again.
- The three adapter tools appear but there are no editorial/... actions: "Editorial Abilities for MCP" isn't active.
- "Permission denied" on an action: the connected user's role can't do it. Use a user with more access, or do that task in wp-admin. For the CSS and footer-script actions, the cause can also be DISALLOW_UNFILTERED_HTML in wp-config.php, or a multisite user who isn't a super admin.
````
