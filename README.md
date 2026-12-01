# kulikala/skills

This repository is a plugin marketplace for Claude Code, the Claude apps and Codex. It lists the plugins for AI agents that Kaz Namba publishes on GitHub. Add the marketplace once, and you can install any of the plugins below by name.

The marketplace is a single file, `.claude-plugin/marketplace.json`, that lists each plugin and the GitHub repository it comes from. This repository contains no plugin code. When you install a plugin, your agent downloads it from that plugin's own repository, at the latest commit of its default branch.

## Plugins

Each plugin adds skills to your agent. A skill is a set of instructions that the agent loads when your request matches what the skill is for, so you use a plugin by describing what you want. `wakariyasu` also adds hooks, shell commands that load its writing rules into each new session. Every plugin below can be installed in Claude Code, the Claude apps and Codex. Each plugin's repository describes the plugin in detail.

| Plugin | What it does | Repository |
|---|---|---|
| `wakariyasu` | Makes the agent write its reports, questions and documents so that a reader who has not followed the agent's work can understand them | [kulikala/wakariyasu](https://github.com/kulikala/wakariyasu) |
| `kabeuchi` | Has the agent think through a complex problem with you before it builds anything: it asks about the intent behind your request, looks at the problem from a wider angle, and agrees on goals and a plan with you | [kulikala/kabeuchi](https://github.com/kulikala/kabeuchi) |
| `kakkoo-ui` | Helps the agent design websites that visitors remember, from landing pages to corporate, brand and careers sites, and keeps app UI restrained | [kulikala/kakkoo-ui](https://github.com/kulikala/kakkoo-ui) |
| `kikitori` | Teaches the agent to use the kikitori command, which transcribes Japanese meeting recordings on your own computer, with speaker labels | [kulikala/kikitori](https://github.com/kulikala/kikitori) |
| `utfpack` | Teaches the agent to use utfpack, a library and command that packs data files into one compact text string for a web page, and turns the string back into the files in the browser | [kulikala/utfpack](https://github.com/kulikala/utfpack) |

> [!NOTE]
> The `kikitori` and `utfpack` plugins do not install the kikitori command or the utfpack library. Follow the README of [kulikala/kikitori](https://github.com/kulikala/kikitori) or [kulikala/utfpack](https://github.com/kulikala/utfpack) to install the command or the library and to check what it requires. The `kikitori` skill is useful only where the agent can run the kikitori command on your computer, such as in Claude Code or Codex, and not in the Claude apps.

## Installation

Choose the section for the agent you use. The marketplace is named `kulikala-skills`, so each plugin is installed as `<plugin>@kulikala-skills`. Run the install command once for each plugin you want.

### Claude Code

<details>
<summary>Install and update in Claude Code</summary>

Run these commands inside Claude Code. Replace `wakariyasu` with the plugin you want.

```text
/plugin marketplace add kulikala/skills
/plugin install wakariyasu@kulikala-skills
```

To update a plugin to the latest version, run these commands in a terminal, then restart Claude Code.

```sh
claude plugin marketplace update kulikala-skills
claude plugin update wakariyasu@kulikala-skills
```

</details>

### Claude apps and Cowork

<details>
<summary>Install in the Claude apps</summary>

In claude.ai on the web or in the Claude desktop app, open **Customize > Plugins**, choose **Add > Add marketplace**, enter `kulikala/skills`, and install the plugins you want. The plugins you install there are also available in the Claude mobile app and in Cowork in the Claude desktop app, when you use the same Claude account.

</details>

### Codex

<details>
<summary>Install and update in Codex</summary>

Run these commands in a terminal. Replace `wakariyasu` with the plugin you want.

```sh
codex plugin marketplace add kulikala/skills
codex plugin add wakariyasu@kulikala-skills
```

You can also run `/plugins` inside Codex and install the plugins from the list. Codex loads plugins when a session starts, so start a new session to use a plugin you have just installed.

To update a plugin to the latest version, refresh the marketplace, then run the same `codex plugin add` command again.

```sh
codex plugin marketplace upgrade kulikala-skills
codex plugin add wakariyasu@kulikala-skills
```

</details>

## License

The marketplace file is available under the [MIT License](LICENSE). Each plugin has its own license, stated in its repository: `kikitori` uses the Apache License 2.0, and `wakariyasu`, `kabeuchi`, `kakkoo-ui` and `utfpack` use the MIT License.
