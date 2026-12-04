# Manager Tools plugins for Claude

Official [Manager Tools](https://www.manager-tools.com) plugins for Claude: claude.ai, the Claude desktop and mobile apps, and Claude Code.

| Plugin | What it does |
|---|---|
| [manager-tools](plugins/manager-tools) | Ask Manager Tools management and career questions |

## Add this marketplace

**claude.ai and the Claude apps:** go to **Customize > Plugins > Add > Add marketplace**, choose **Add from a repository**, and enter `manager-tools-hq/claude-plugins`. Then add a plugin from the list and connect it from its **Connectors** tab. The plugin's README has the full steps. Turn on **Sync automatically** for the marketplace: without it you only get new versions when you select **Check for updates**.

**Claude Code:**

```
/plugin marketplace add manager-tools-hq/claude-plugins
/plugin install manager-tools@manager-tools
```

Claude Code doesn't update plugins from this marketplace unless you turn it on: run `/plugin`, open **Marketplaces**, select `manager-tools` and turn on auto-update.

After an update, start a new chat. A chat started before the update keeps following the old instructions.

Each plugin's README covers what it needs and what it sends.

## Terms

Use of these plugins is governed by the [Manager Tools Terms of Service](https://www.manager-tools.com/terms-service). See [LICENSE](LICENSE).
