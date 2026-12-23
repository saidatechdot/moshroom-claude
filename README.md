# Mushrum for Claude

Put the app you built with Claude live on [Mushrum](https://mushrum.app) in one sentence. Claude puts it live, adds a database or storage if your app needs one, lets you try changes on a test copy before publishing them, and reads your logs when something breaks. Anything that costs money or changes a live app waits for your yes.

## Install

In Claude Code:

```
/plugin marketplace add saidatechdot/moshroom-claude
/plugin install mushrum@mushrum
```

Claude Code then asks for your **Mushrum key**. Get it on the **Connect Claude** page of your Mushrum dashboard (sign up free at [mushrum.app](https://mushrum.app/signup)).

Then open your project and say:

> Put this live on Mushrum

Needs Node 20 or newer (Claude Code already has it).

Using Claude in the browser or the desktop app instead? Add Mushrum as a connector there: **Settings → Connectors → Add custom connector**, with the address `https://mushrum.app/mcp`. You sign in with your Mushrum account; no key to copy. See [Deploy with AI](https://mushrum.app/docs/deploy-with-ai).

## What Claude can do

Put a folder live, move an app from Lovable, add databases and storage, change settings, connect a domain, add sign-in for your app's users, make a test copy and publish it, go back a version, and read logs and your bill.

Only you can delete projects or data, see passwords, or change your package and limits. A Mushrum key is blocked from all of these.

## What this plugin runs and sends

- **A skill**, `put-it-live`: instructions for Claude on how to put an app live safely (ask before money or changing a live app). It runs nothing by itself.
- **A connector**, `plugins/mushrum/server/index.mjs`: one readable file of plain Node with no packages. Claude Code starts it with `node` on your computer. It only talks to your Mushrum address (`https://mushrum.app` unless you change it), with your key, over HTTPS.
- **What it uploads:** when you ask Claude to deploy a folder, it packs that folder with your system's `tar` and uploads it to Mushrum. It always leaves out `node_modules`, `.git`, `.env` files, `*.pem` and `*.key` files and similar. From `.env` files it sends only the setting **names** (so Mushrum can tell you what is missing), never their values.
- **What else it sends:** the requests Claude makes through the tools (project names, settings you asked for, which logs to read). Nothing from your conversation beyond that, and nothing to anyone but Mushrum.
- **What it keeps on your computer:** nothing. Your key is stored by Claude Code as a sensitive setting.

## Privacy Policy

The connector sends your app's code and the requests above to Mushrum, which runs on Amazon Web Services in the United States (us-east-1). How Mushrum collects, uses, stores, shares and deletes that data, how long it keeps it, and how to reach us is in the full policy: **https://mushrum.app/privacy**. Terms of service: https://mushrum.app/terms.

Questions or a data request: hello@mushrum.app.

## Support

Docs: [mushrum.app/docs](https://mushrum.app/docs) (for agents: [mushrum.app/llms.txt](https://mushrum.app/llms.txt)). Help: hello@mushrum.app.

## For maintainers

`plugins/mushrum/server/index.mjs` is a straight copy of `mcp/index.js` from the Mushrum repo (no build step, no dependencies). To release a change, copy it over, bump `version` in `plugins/mushrum/.claude-plugin/plugin.json`, and push. People get it on their next plugin update. Check it first with:

```bash
claude plugin validate .
```

## License

MIT. See [LICENSE](LICENSE).
