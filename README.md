# Presslane SEO plugin

Presslane SEO gives your AI agent real search data about your shop and step-by-step skills for the common SEO jobs, so its advice fits your website instead of being generic.

The plugin adds two things in one step: the connection to Presslane SEO, and twelve skills that use it.

## What you can ask for

- "Audit my website and tell me what to fix first."
- "Research keywords for embroidered workwear in Leeds and shortlist the best ones."
- "What does competitor.com rank for that I don't?"
- "Track my rankings for these keywords and tell me what changed."
- "Which of my pages are close to the first page of Google?"

Not sure where to start? Run the `seo-coach` skill. It looks at where your site stands and picks the next step.

## Install

You need a Presslane SEO login. Presslane sets one up for each shop it works with; to ask for one, email support@presslane.ai.

**Claude (web, desktop app and Cowork).** Download [the plugin ZIP](https://seo.presslane.ai/plugin/presslane-seo.zip). In Claude, open **Customize → Plugins**, select **Add → Upload plugin** and choose the file.

**Claude Code.** Run these two commands inside Claude Code:

```text
/plugin marketplace add njerucyrus/presslane-seo-plugin
/plugin install presslane-seo@presslane
```

**Codex.** Run these in your terminal:

```bash
codex plugin marketplace add njerucyrus/presslane-seo-plugin
codex plugin add presslane-seo@presslane
```

**ChatGPT, Cursor and other agents.** Follow [Connect your AI agent](https://seo.presslane.ai/guides/connect-your-agent).

The first time your agent uses Presslane SEO, a sign-in window opens in your browser. Sign in and select **Allow**. There is no API key to set up.

To check the connection, ask: "Use Presslane SEO to check my connection and list my projects. Do not run any research."

## Skills

- [ai-prompt-research](https://seo.presslane.ai/guides/skills/ai-prompt-research)
- [ai-visibility-audit](https://seo.presslane.ai/guides/skills/ai-visibility-audit)
- [competitive-landscape](https://seo.presslane.ai/guides/skills/competitive-landscape)
- [competitor-analysis](https://seo.presslane.ai/guides/skills/competitor-analysis)
- [keyword-clustering](https://seo.presslane.ai/guides/skills/keyword-clustering)
- [keyword-research](https://seo.presslane.ai/guides/skills/keyword-research)
- [link-prospecting](https://seo.presslane.ai/guides/skills/link-prospecting)
- [local-seo](https://seo.presslane.ai/guides/skills/local-seo)
- [seo-audit](https://seo.presslane.ai/guides/skills/seo-audit)
- [seo-coach](https://seo.presslane.ai/guides/skills/seo-coach)
- [seo-project-setup](https://seo.presslane.ai/guides/skills/seo-project-setup)
- [seo-report](https://seo.presslane.ai/guides/skills/seo-report)

## Help

Guides are at https://seo.presslane.ai/guides. For anything else, email support@presslane.ai.

## Licence

MIT. The skills are adapted from an open-source project; its licence is in `LICENSE`.
