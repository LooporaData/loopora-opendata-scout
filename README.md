# Open Dataset Scout

Find and rank public healthcare datasets, and follow the research news that moves them, from Claude, Grok Build, ChatGPT, Gemini, or Copilot.

Open Dataset Scout crawls Hugging Face, PhysioNet, HealthData.gov and CDC, TCIA, openFDA and MetaboLights. It scores each dataset twice: how useful the data is, and how freely its license lets you use it. It also groups research news into topics and stories. Through this plugin the assistant can:

- search and filter datasets by source, lane, license, commercial use, score and portal status
- open a dataset with every stored field and its ingest history
- list trending research topics, open a topic with its stories and sources, and search the news
- register a dataset on the Loopora portal, delete its stored copy, and start a crawl, after you confirm

The plugin connects to `https://opendata.core.looporadata.ai/mcp`. Sign in with your Loopora account. Access is limited to Loopora staff.

## Claude Code

```bash
claude plugin marketplace add LooporaData/loopora-opendata-scout
claude plugin install opendata-scout@loopora-opendata-scout
```

Enable the plugin and sign in when Claude asks.

## Claude on the web

Add a custom connector for `https://opendata.core.looporadata.ai/mcp`. Under advanced settings, set the OAuth client ID to `1dnoek2vcvrullh47elans075o`, then sign in.

## Grok Build

```bash
grok plugin install LooporaData/loopora-opendata-scout --trust
```

Sign in when Grok asks.

## ChatGPT, Gemini, and Copilot

Add `https://opendata.core.looporadata.ai/mcp` with OAuth client ID `1dnoek2vcvrullh47elans075o`, and sign in.

- ChatGPT: Plugins, then add a custom MCP server.
- Gemini: add a custom app by URL.
- Copilot: an admin adds the same URL.
