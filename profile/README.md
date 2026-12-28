<p align="center">
  <a href="https://moonvers.com/?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/Github.png">
      <img src="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/brand-panel.svg" width="480" alt="moonvers.com — One command. Live in minutes.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://moonvers.com/?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch"><b>Website</b></a>
  &nbsp;·&nbsp;
  <a href="https://moonvers.com/connect/?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch"><b>Connect your AI</b></a>
  &nbsp;·&nbsp;
  <a href="https://moonvers.com/help/getting-started?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch"><b>Docs</b></a>
  &nbsp;·&nbsp;
  <a href="https://moonvers.com/pricing?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch"><b>Pricing</b></a> <sub>(Free plan included)</sub>
</p>

<br/>

Build your app in Claude, ChatGPT or Cursor. Moonvers takes it from your first prompt to a live HTTPS address. From the same conversation, you can connect PostgreSQL, check visitor traffic and roll back a release.

## Quick start

1. **Add the connector** to your AI tool. You sign in to moonvers in the browser and approve access; no API key goes into the chat.

   ```text
   https://mcp.moonvers.com
   ```

   Setup steps for Claude, ChatGPT, Cursor, VS Code, Gemini CLI and Devin Desktop: [Deploy from any AI chat](https://moonvers.com/connect/?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch).
2. **Ask for your app** in the chat, for example: *"Build me an event page for the Riverbend Summer Picnic where guests can RSVP, with a database for guests. Launch it on moonvers and send me the link."*

   Already have the project? If it is open in an AI coding tool that can read its files (Claude Code, Cursor, Codex and others), ask it to deploy. If you only have the files, upload a ZIP with the **+ New mission** button in the moonvers app.
3. **Keep running it from the chat**: *"Connect my domain."* · *"Roll back to yesterday's version."* · *"How many visitors did I get this week?"*

   Every project gets a free address. Connecting your own domain is on paid plans.

New here? Start with the [getting started guide](https://moonvers.com/help/getting-started?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch) or open the ready-made version of the app above, event-rsvp ([code](https://github.com/moonvers/moonvers-examples/tree/main/event-rsvp)), from the first prompt to a follow-up change.

<p align="center">
  <img src="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/dashboard.png" width="100%" alt="Moonvers dashboard with visitor traffic, storage usage and recent activity">
  <br/><sub>Track traffic, storage and recent activity across your apps. Demo data.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/project-overview.png" width="100%" alt="Moonvers project overview with health, visitors, live preview and versions">
  <br/><sub>Check project health, preview your site and review recent versions. Demo data.</sub>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/database.png" width="100%" alt="Moonvers database storage and a list of available backups">
  <br/><sub>See how much storage your database uses and which backups are available. Demo data.</sub>
</p>

## What moonvers runs for your app

- **🗄️ Database:** A managed PostgreSQL database, up to one per project, on every plan — Free included. Created when your app asks for it, connected for you.
- **🚀 Hosting & deploy:** Your app goes live on a free HTTPS address. Your agent reports when it is up, or tells you why a deploy failed, from the deploy history.
- **🌐 Custom domains:** Add your own domain, verify it and check it, step by step. <sub>(paid plans)</sub>
- **⏪ Versions & rollback:** See your app's earlier versions and restore a saved code version in one step. Your app's data in its database is kept.
- **📈 Analytics:** Visitors over 7 and 30 days, your top pages and where visitors came from.
- **🔒 Password protection:** Put a password on a project while you work on it.
- **🔐 Environment variables:** List, set and remove them. Secret values are typed on moonvers's own page, never in chat.
- **👥 Team access:** Invite members and set their roles. <sub>(paid plans)</sub>
- **📦 Export:** The project owner downloads the code of the live version or any of the last 10 versions, as deployed.

## Open source on GitHub

- **[moonvers-skill](https://github.com/moonvers/moonvers-skill)**: the moonvers Skill: teaches any AI agent to build, launch and run apps on moonvers, database included. Files for Claude, ChatGPT, Cursor, Copilot and Gemini, plus AGENTS.md for Codex and other agents. MIT licensed.
- **[moonvers-examples](https://github.com/moonvers/moonvers-examples)**: small apps that deploy to moonvers as they are, each with a one-line prompt for your AI agent, including the event page with RSVPs from the quick start, an Express guestbook and a Next.js app, each with a managed PostgreSQL database. Use one as a template. MIT licensed.
- **Deployment from GitHub Actions** is temporarily unavailable through the public action. For a manual deployment, [connect your AI tool](https://moonvers.com/connect/).

## Connect

- **Connector (MCP) address:** the one in the [quick start](#quick-start), to copy from there.
- **Setup for Claude, ChatGPT, Cursor, VS Code, Gemini CLI and Devin Desktop:** [Deploy from any AI chat](https://moonvers.com/connect/?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch)
- **Agent instructions (Skill):** [moonvers-skill](https://github.com/moonvers/moonvers-skill), versioned and updated with the product
- **CI / GitHub Actions:** [Deploying from GitHub Actions](https://moonvers.com/docs/github-actions-ci-cd?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch)

## Show where your app runs

Running on moonvers? Show it in your README:

<a href="https://moonvers.com/?utm_source=github&utm_medium=badge&utm_campaign=made-with">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/badge-made-with-moonvers-dark.svg">
    <img src="https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/badge-made-with-moonvers-light.svg" alt="made with moonvers" height="40">
  </picture>
</a>

```md
[![made with moonvers](https://raw.githubusercontent.com/moonvers/.github/main/profile/assets/badge-made-with-moonvers-light.svg)](https://moonvers.com/?utm_source=github&utm_medium=badge&utm_campaign=made-with)
```

## Security and trust

- **Report a vulnerability privately:** use **Report a vulnerability** in the Security tab of any of our public repositories, or email [admin@moonvers.com](mailto:admin@moonvers.com). Please don't open a public issue. Details: [SECURITY.md](https://github.com/moonvers/.github/blob/main/SECURITY.md).
- **Is moonvers up?** [moonvers.com/status](https://moonvers.com/status?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch)

## Support and community

- **Help with your account or a project:** the [contact page](https://moonvers.com/contact?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch), or email [admin@moonvers.com](mailto:admin@moonvers.com).
- **A wrong fact in the Skill or a broken example:** open an issue in [moonvers-skill](https://github.com/moonvers/moonvers-skill/issues) or [moonvers-examples](https://github.com/moonvers/moonvers-examples/issues).
- **Questions and ideas:** [Discussions in moonvers-skill](https://github.com/moonvers/moonvers-skill/discussions).

---

<p align="center">
  <a href="https://moonvers.com/changelog?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">Changelog</a> ·
  <a href="https://moonvers.com/status?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">Status</a> ·
  <a href="https://moonvers.com/security?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">Security</a> ·
  <a href="https://github.com/moonvers/.github/blob/main/SUPPORT.md">Support</a> ·
  <a href="https://moonvers.com/contact?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">Contact</a> ·
  <a href="https://moonvers.com/llms.txt">llms.txt</a>
</p>

<p align="center"><sub>Built by <a href="https://moonvers.com/about?utm_source=github&utm_medium=org-readme&utm_campaign=gh-launch">MOXIE A.R. LTD</a></sub></p>
