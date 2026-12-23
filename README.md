# Mushrum for Claude

Put the app you built with Claude live on [Mushrum](https://mushrum.app) in one sentence. Claude puts it live, adds a database or storage if your app needs one, lets you try changes on a test copy before publishing them, and reads your logs when something breaks. Anything that costs money or changes a live app waits for your yes.

## Install

In Claude Code, add Mushrum from Claude's plugin directory, or add this repository as a plugin marketplace and install **mushrum**. Turn on auto-update for it so you always have the newest version.

The first time Claude uses Mushrum, it asks you to sign in with your Mushrum account in the browser (sign up free at [mushrum.app](https://mushrum.app/signup)). There is no key to copy. Claude sends your app's files straight from the chat, so no GitHub is needed; a project with a connected GitHub or GitLab repo deploys from that instead.

Then open your project and say:

> Put this live on Mushrum

Using Claude in the browser or the desktop app instead? Add Mushrum as a custom connector: open **[claude.ai/plugins](https://claude.ai/plugins)** (in Claude: Settings → Connectors, then scroll to **Find and add more plugins**; fallback [claude.ai/customize/connectors](https://claude.ai/customize/connectors)), at the top choose **Add → Add custom connector**, paste `https://mushrum.app/mcp` and choose **Continue**. Claude fills in the name and OAuth; choose **Add**, then sign in to Mushrum and allow. In a chat, choose **+ → Connectors** and switch on Mushrum. On a Team or Enterprise plan an Owner adds it first (Organization settings → Connectors → Add → Custom → Web). You sign in with your Mushrum account; no key to copy. See [Deploy with AI](https://mushrum.app/docs/deploy-with-ai).

## What Claude can do

Put a folder live, move an app from Lovable, add databases and storage, change settings, connect a domain, add sign-in for your app's users, make a test copy and publish it, go back a version, and read logs and your bill.

Only you can delete projects or data, see passwords, or change your package and limits, on the Mushrum website. Claude can't do any of these.

## What this plugin runs and sends

- **A skill**, `put-it-live`: instructions for Claude on how to put an app live safely (ask before money or changing a live app). It runs nothing by itself.
- **A connector**: Mushrum's hosted server at `https://mushrum.app/mcp`, listed in the plugin's connector file. Nothing is installed or run on your computer. You sign in with your Mushrum account (OAuth); Claude Code keeps the sign-in.
- **What it sends:** the requests Claude makes through the tools (project names, settings you asked for, which logs to read). Your app's code: when you ask Claude to put an app live without a connected repo, Claude sends that app's files (never its secrets files, keys or installed packages); otherwise Mushrum gets the code from the repo you connected. Nothing from your conversation beyond that, and nothing to anyone but Mushrum.

## Privacy Policy

The connector sends the requests above to Mushrum, which builds your app from the files Claude sent or from your connected repo. Mushrum runs on Amazon Web Services in the United States (us-east-1). How Mushrum collects, uses, stores, shares and deletes that data, how long it keeps it, and how to reach us is in the full policy: **https://mushrum.app/privacy**. Terms of service: https://mushrum.app/terms.

Questions or a data request: hello@mushrum.app.

## Support

Docs: [mushrum.app/docs](https://mushrum.app/docs) (for agents: [mushrum.app/llms.txt](https://mushrum.app/llms.txt)). Help: hello@mushrum.app.

## For maintainers

The plugin is a skill plus a pointer to the hosted connector, so there is nothing to build. To release a change, edit the skill, raise the version in the plugin's manifest, check it with Claude Code's plugin validator, and push.

## License

MIT. See [LICENSE](LICENSE).
