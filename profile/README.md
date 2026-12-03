<p align="center">
  <a href="https://apppage.net">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/apppage-net/.github/main/profile/logo-dark.png">
      <img src="https://raw.githubusercontent.com/apppage-net/.github/main/profile/logo.png" alt="AppPage.net" width="360">
    </picture>
  </a>
</p>

<p align="center">
  <b>Everything a mobile app needs after launch, free.</b><br>
  A website, privacy policy, terms, account deletion page and app-ads.txt for your Google Play or App Store app,<br>
  plus ASO tools and an MCP server with app store data for AI agents.
</p>

<p align="center">
  <a href="https://apppage.net">Website</a> ·
  <a href="https://apppage.net/tools">Free tools</a> ·
  <a href="https://apppage.net/developers">MCP server &amp; API</a> ·
  <a href="https://apppage.net/pricing">Pricing</a>
</p>

---

### Open source

| Project | |
|---|---|
| **[app-ads-txt-validator](https://github.com/apppage-net/app-ads-txt-validator)** | Check app-ads.txt the way AdMob and other ad networks read it. CLI (`npx app-ads-txt-validator example.com`), Node library and GitHub Action. [![npm](https://img.shields.io/npm/v/app-ads-txt-validator)](https://www.npmjs.com/package/app-ads-txt-validator) |
| **[aso-skills](https://github.com/apppage-net/aso-skills)** | 20 agent skills for App Store Optimization and app launch: audits, keyword ranks, metadata checks, competitors, reviews, data safety, privacy policy, account deletion and app-ads.txt. For Claude Code, Codex, Cursor and Gemini CLI (`npx skills add apppage-net/aso-skills`), running on the AppPage.net MCP server. |
| **[apppage-mcp](https://github.com/apppage-net/apppage-mcp)** | Remote MCP server: Google Play and App Store search, details, reviews, privacy labels and charts, plus tools to build app websites. Works with Claude, ChatGPT, Cursor and VS Code. |

### What AppPage.net does

- **App website** at `yourapp.apppage.net` (or your own domain), built from your store listing and kept in sync
- **Privacy policy, terms, account deletion and support pages** from generators that read what your app declares in the store
- **app-ads.txt hosting** for AdMob and other ad networks, validated line by line
- **Universal Links / App Links** files, feature request board, bug reports, beta sign-up, promo codes, changelog, press kit, status page
- **Free ASO tools:** audit, keyword rank checker, competitor comparison, icon and screenshot generators, SDK detector

### Connect your AI assistant

**Claude:** add the [AppPage.net plugin from the Claude directory](https://claude.ai/directory/apppage-net) in one click.

**ChatGPT:** connect the [AppPage.net plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6afc829ae1a8819198b8ce5f13504ddc) in one click.

**Claude Code** and other MCP clients:

```bash
claude mcp add --transport http apppage https://apppage.net/mcp
```

Agent skills on top of it: [apppage-net/aso-skills](https://github.com/apppage-net/aso-skills).

Listed on the [official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=net.apppage) as `net.apppage/app-data`.

---

<sub>Made in Istanbul by Phitime · <a href="mailto:info@apppage.net">info@apppage.net</a></sub>
