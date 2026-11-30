<p align="center">
  <img src="assets/logo.svg" alt="Cratis Direct" width="220">
</p>

<h1 align="center">Cratis Direct for Claude</h1>

<p align="center">
  Read your product work, file issues, ask questions and steer governed agent work, from Claude, signed in as you.
</p>

<p align="center">
  <a href="https://docs.cratis.direct/mcp/connecting/"><img alt="Documentation" src="https://img.shields.io/badge/docs-docs.cratis.direct-3b82f6"></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-green"></a>
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-d97757">
  <img alt="MCP" src="https://img.shields.io/badge/MCP-remote%20server-0f172a">
  <a href="https://discord.gg/kt4AMpV8WV"><img alt="Cratis Discord" src="https://img.shields.io/badge/chat-Cratis%20Discord-5865f2?logo=discord&logoColor=white"></a>
</p>

---

[Cratis Direct](https://cratis.direct) is where your product work, content and governed agent work come together. This
plugin connects Claude to it, so you can ask Claude about your work and have it act for you, with the access you
approve and nothing more. It works in the Claude app on **iPad, iPhone and the web**, in **Claude Desktop** and in
**Claude Code**.

> Claude never approves a request or publishes on your behalf. Approval stays with people in Cratis Direct.

## Install

### Claude on the web, Desktop, iPad and iPhone

1. Open Claude and go to **Settings**, then **Connectors**.
2. Find **Cratis Direct** in the directory and choose **Connect**.
3. Sign in with GitHub when the browser opens, choose the organization to work in and approve the access you want
   Claude to have.

### Claude Code

Add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add Cratis/direct-claude-plugin
/plugin install cratis-direct@cratis
```

The connector comes with the plugin. Run `/mcp`, choose **cratis-direct** and select **Authenticate** to sign in.

Prefer only the connector, without the plugin's guidance for Claude? Add it directly:

```bash
claude mcp add --transport http direct https://app.cratis.direct/mcp
```

A sign-in is for one organization. To work in another, add the connector again and choose that organization.

## Things you can ask

Once you are connected, talk to Claude the way you would to a colleague.

| Ask | What happens |
| --- | --- |
| "What is waiting on me in Cratis Direct?" | Claude lists the work that needs you. |
| "Search our work for the flaky login spec and tell me where it stands." | Claude searches work across your repositories and summarizes the state. |
| "Where is the journey for issue 1234 stuck?" | Claude reads the journey, the latest gate evaluation and the evidence behind it. |
| "File an issue in the web repository: the invoice export drops the last row." | Claude checks for likely duplicates first, then files it or shows you the candidates. |
| "Comment on that issue that I can reproduce it on the staging data, and label it `bug`." | Claude comments and sets the labels as you. |
| "Start governed work on this issue." | Cratis Direct starts a journey, or returns a link for the person who may approve a higher ceiling. |
| "The agent asked a question about the retry policy. Here is my answer..." | Claude answers the open agent question on your behalf. |
| "Which of my runners are healthy and have room for more work?" | Claude lists your runners with their state, health and load. |
| "While reviewing I noticed we log tokens in debug mode. Capture that." | Claude sends the observation to your Capture and nothing else. |

Claude reads before it writes, uses the narrowest tool for the job and tells you exactly what it touched, with the
identifier, so you can find it in Cratis Direct.

## Access you approve

You choose what Claude may do at sign-in, and you can sign in again at any time to change it.

| Access | What it allows |
| --- | --- |
| Read | Read your work, content, status and product knowledge. |
| Write content | File issues, answer questions and ask Cratis Direct to start governed work. |
| Work | Comment on and label issues, and start and steer work as you. |
| Write captures | Send what Claude notices to your Capture, and nothing else. |

A client that asks for nothing gets read access only. If Claude tells you an access was not approved, sign in to the
connector again and add it.

## What this sends, and where

Claude sends your requests to Cratis Direct at `https://app.cratis.direct/mcp` over HTTPS, signed in with your own
sign-in through [Cratis Identity](https://identity.cratis.direct). Nothing is sent anywhere else. This plugin contains
no secret: there is no token, key or password in it, and `.mcp.json` names only the server address.

## What is in this repository

| Path | What it is |
| --- | --- |
| `.claude-plugin/plugin.json` | The plugin's name, description and version. |
| `.claude-plugin/marketplace.json` | Lets Claude Code install the plugin from this repository. |
| `.mcp.json` | The connector: the Cratis Direct MCP server address. |
| `skills/cratis-direct/SKILL.md` | The guidance that tells Claude how to work with Cratis Direct. |
| `assets/` | The Cratis Direct logo and icon. |

This repository is generated from the Cratis Direct source and published on every release, so changes are not made
here by hand and pull requests cannot be merged. Report a problem or ask for something in the
[Cratis Discord](https://discord.gg/kt4AMpV8WV) or on an [issue](../../issues).

## Learn more

- [Connect a client to Cratis Direct](https://docs.cratis.direct/mcp/connecting/): sign-in, organizations, what to approve and how to fix refusals.
- [Tools and the access each needs](https://docs.cratis.direct/mcp/tools/).
- [Cratis Direct](https://cratis.direct).

Released under the [MIT license](LICENSE).
