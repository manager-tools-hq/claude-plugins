# Manager Tools for Claude

Bring Manager Tools guidance into Claude. Ask management and career questions and get answers built from Manager Tools podcasts and guidance, with links to the episodes.

## What you need

- A Manager Tools account with access to the Manager Tools AI tools. You sign in with it once when you connect the plugin.

## Install

**claude.ai in a browser and the Claude desktop app**

The steps are the same in both. It takes about five minutes, and you'll need your Manager Tools website login.

1. **Add the marketplace.** Go to **Customize > Plugins**, click **Add > Add marketplace**, choose **Add from a repository**, and enter `manager-tools-hq/claude-plugins`.
2. **Turn on updates.** Open the `manager-tools-hq/claude-plugins` marketplace and turn on **Sync automatically**. Manager Tools can't push new versions to you. Without this you only get them when you select **Check for updates**.
3. **Add the plugin.** Find **manager-tools** in the marketplace's list and add it. Claude warns that the plugin "includes components that run code." That code is a small check used only in Claude Code: it looks for "Ask MT" at the start of your message and sends nothing anywhere. Click **Continue**.
4. **Connect your Manager Tools account.**
   - Open the plugin's **Connectors** tab and click **Connect** next to `manager-tools`.
   - A connector settings screen may open, with Authentication and OAuth client options. Leave the settings as they are and confirm.
   - A page on manager-tools.com opens. Sign in with your usual Manager Tools login.
   - The first time you sign in, we ask you to confirm that model training is turned off in your Claude account. You can check this in Claude under **Settings > Privacy**.
5. **Let it look things up without asking.** Go to **Customize > Connectors > manager-tools** and set **Read-only tools** to **Always allow**. If you skip this, Claude asks your permission every time it looks something up.
6. **Start a new chat.** Chats that were already open won't see the plugin.

**If something isn't working**

- If Claude says Manager Tools isn't connected, repeat step 4 and then start a new chat.
- If the manager-tools.com sign-in rejects you, contact Manager Tools.

**Claude Code**

```
/plugin marketplace add manager-tools-hq/claude-plugins
/plugin install manager-tools@manager-tools
```

Then run `/mcp`, select `manager-tools` and sign in.

Claude Code doesn't update plugins from this marketplace unless you turn it on: run `/plugin`, open **Marketplaces**, select `manager-tools` and turn on auto-update. To update by hand, run `claude plugin update manager-tools@manager-tools`.

## Keep it up to date

- **Turn on updates** as described above. Manager Tools can't push a new version to you.
- **Start a new chat after an update.** A chat you started before an update keeps following the old instructions from its earlier answers, even after the plugin or server changes.

## Use it

- **Ask a question.** Start with "Ask MT" or "Ask Manager Tools", for example "Ask MT: how do I give feedback to a peer?" Claude also uses Manager Tools for management questions without the prefix.

## What it sends and where

The plugin connects Claude to the Manager Tools server at `mcp.manager-tools.com`. Claude sends it your question, as Claude rewrites it to stand alone. If you ask Claude to improve something you wrote, the question includes that text. If the first search doesn't answer the question, Claude searches once more with a short sample answer it writes. The [Manager Tools privacy policy](https://www.manager-tools.com/privacy-policy) explains how Manager Tools handles what it receives.

In Claude Code, the plugin also runs a small hook on each message you send. It checks whether the message starts with "Ask MT" and, if so, tells Claude to use Manager Tools. It sends nothing anywhere.

## Terms

Use of this plugin is governed by the [Manager Tools Terms of Service](https://www.manager-tools.com/terms-service). See [LICENSE](LICENSE).
