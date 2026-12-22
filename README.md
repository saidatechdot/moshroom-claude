# Moshroom for Claude Code

Put the app you built with Claude live on [Moshroom](https://mushrum.app) in one sentence. Claude deploys it to dev, adds a database or storage if your app needs one, sends it to prod when you are happy, and reads your logs when something breaks. Anything that costs money or changes prod waits for your yes.

## Install

In Claude Code:

```
/plugin marketplace add saidatechdot/moshroom-claude
/plugin install moshroom@moshroom
```

Claude Code then asks for your **Moshroom key**. Get it on the **Connect Claude** page of your Moshroom dashboard.

Then open your project and say:

> Put this live on Moshroom

Needs Node 20 or newer (Claude Code already has it).

## What Claude can do

Put a folder live, add databases and storage, change settings, send dev to prod, go back a version, and read logs and your bill.

Only you can delete projects or data, see passwords, or change your package and limits. A Moshroom key is blocked from all of these.

## For maintainers

`plugins/moshroom/server/index.mjs` is the `mcp/` package from the Moshroom repo bundled into one file:

```bash
npx esbuild mcp/index.js --bundle --minify --platform=node --format=esm --target=node20 \
  --outfile=plugins/moshroom/server/index.mjs \
  --banner:js="import { createRequire } from 'node:module'; const require = createRequire(import.meta.url);"
```

To release a change, rebuild it, bump `version` in `plugins/moshroom/.claude-plugin/plugin.json`, and push. People get it on their next plugin update.
