# RankJet for Claude Code

Connects Claude Code to your [RankJet](https://rankjet.co) account. Your assistant can read your sites, keywords,
content calendar, articles, search performance and SEO Health, and take a few actions: add and schedule keywords,
start today's article, record that you published an article on your own site, and publish or move an article once
you say yes.

## Install

In a Claude Code session:

```
/plugin marketplace add rankjet-co/claude-plugin
/plugin install rankjet@rankjet
```

Then run `/mcp`, choose the entry named `rankjet` (listed as `plugin:rankjet:rankjet`) and sign in with your RankJet account in the browser.

Already connected RankJet as a connector on claude.ai? Claude Code then uses that connection, and the plugin adds the RankJet skill on top. No second sign-in is needed.

## What you need

A RankJet account with at least one finished site: https://rankjet.co

## Update

```
/plugin marketplace update rankjet
```

## License

MIT
