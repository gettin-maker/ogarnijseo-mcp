<p align="center">
  <a href="https://www.ogarnijseo.pl">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo-light.png" width="320" alt="ogarnijseo">
    </picture>
  </a>
</p>

<h1 align="center">ogarnijseo MCP</h1>

<p align="center">
  SEO and AI visibility for Polish-language websites, right inside Claude, ChatGPT, Cursor and Codex.<br>
  <a href="https://www.ogarnijseo.pl">Website</a> ·
  <a href="https://www.ogarnijseo.pl/audyt">Free audit</a> ·
  <a href="#connect">Connect</a> ·
  <a href="#po-polsku">Po polsku</a>
</p>

---

[ogarnijseo](https://www.ogarnijseo.pl) audits your website the way Google and ChatGPT see it: what your customers search for, which of their questions your site has no page for, what is broken, and who gets recommended instead of you.

This MCP server gives your AI assistant the same data, so you can say *"fix the SEO on my site"* and it knows exactly what to change, in which file, and can check the result after you deploy.

It is a **remote server**. Nothing to install, no API key to paste: you add one URL and log in with a code from your email.

```
https://www.ogarnijseo.pl/api/mcp
```

## What your AI can do with it

- **Find what to fix.** The problems from your latest audit, most urgent first, each with the affected pages.
- **Fix and verify.** Step-by-step instructions your assistant can apply in your codebase or CMS, then a live re-check of the page to confirm the fix works.
- **Plan new pages people actually search for.** Real questions from Google that your site doesn't answer yet, with monthly search volume from Google Ads Keyword Planner, plus research on what the top results cover.
- **Read your Google Search Console.** Clicks, impressions, queries and pages, explained in plain words: what grows, what drops, what to do this week.
- **Check AI visibility.** Whether ChatGPT recommends your business for your customers' questions, who it recommends instead, and which sources it reads.
- **See the competition.** Who Google shows above you for your customers' questions.

Ready-made prompts are included, so your assistant can run common workflows in one step: fix SEO issues, write a new page, show what to do next, get recommended by AI, explain Search Console.

## Connect

You need a free ogarnijseo account. The first time you connect, a login page opens: enter your email, type the code you receive and click allow. Your audit is ready after a [free scan of your site](https://www.ogarnijseo.pl/audyt).

### Claude (claude.ai, desktop, mobile)

Settings → Connectors → **Add custom connector** → name `ogarnijseo`, URL `https://www.ogarnijseo.pl/api/mcp` → **Connect**.

### ChatGPT

Settings → Apps & Connectors → Advanced → turn on **Developer mode**. Then **Create**, name `ogarnijseo`, paste the URL above and choose OAuth.

### Claude Code

```bash
claude mcp add --transport http ogarnijseo https://www.ogarnijseo.pl/api/mcp
```

Then run `/mcp`, pick `ogarnijseo` and log in.

### Codex

```bash
codex mcp add ogarnijseo --url https://www.ogarnijseo.pl/api/mcp
codex mcp login ogarnijseo
```

### Cursor

Add to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "ogarnijseo": { "url": "https://www.ogarnijseo.pl/api/mcp" }
  }
}
```

Cursor opens the login page by itself.

### Lovable

Connectors → Add custom → MCP server → name `ogarnijseo`, paste the URL above → **Add & authorize**.

### Any other MCP client

Use the Streamable HTTP transport with the URL above. The server supports OAuth 2.1 with dynamic client registration (RFC 7591) and PKCE. API keys (`Authorization: Bearer ogs_…`) work too and are created in your ogarnijseo account settings.

## Try it

After connecting, just ask:

- *"What should I fix first on my site?"*
- *"Fix the SEO issues ogarnijseo found and check them after I deploy."*
- *"Which page should I write next? Do the research and write it."*
- *"Does ChatGPT recommend my business? What should I change?"*
- *"How is my site doing in Google this month?"*

## Free and paid

| | Free account | Paid |
|---|:---:|:---:|
| Problems found on your site, with descriptions | ✓ | ✓ |
| Live re-check of a fix | ✓ | ✓ |
| Google Search Console data | ✓ | ✓ |
| ChatGPT visibility and competitors | ✓ | ✓ |
| Next steps | ✓ | ✓ |
| Step-by-step fixes and ready prompts | | ✓ |
| Full-site crawl (up to 2,500 pages) | | ✓ |
| New page topics with search volumes, research, writing prompts | | ✓ |

The plan built for AI assistants costs 109 PLN per month. Current prices: [ogarnijseo.pl/#ceny](https://www.ogarnijseo.pl/#ceny).

## Privacy

The server only returns data about websites on your own ogarnijseo account. The content of your conversations with your AI assistant never reaches us; we log which tool was called and when. Details: [ogarnijseo.pl/prywatnosc](https://www.ogarnijseo.pl/prywatnosc).

## Support

Email [kontakt@ogarnijseo.pl](mailto:kontakt@ogarnijseo.pl) or use the chat on [ogarnijseo.pl](https://www.ogarnijseo.pl). Bug reports and connection problems are also welcome as [issues](../../issues).

---

## Po polsku

**ogarnijseo MCP** łączy twoje AI (Claude, ChatGPT, Claude Code, Codex, Cursor, Lovable) z audytem twojej strony w [ogarnijseo](https://www.ogarnijseo.pl). Piszesz „popraw SEO mojej strony”, a AI wie, co jest źle, poprawia to i sprawdza na żywo, czy działa. Pokazuje też, czego ludzie szukają w Google, a ty nie masz o tym podstrony (z liczbą wyszukiwań), co mówi twoje Search Console i czy ChatGPT poleca twoją firmę.

Adres serwera: `https://www.ogarnijseo.pl/api/mcp`. Nic nie instalujesz i nie wklejasz klucza: przy pierwszym połączeniu logujesz się kodem z maila i klikasz „Zezwól”. Kroki dla każdej aplikacji są wyżej, w sekcji [Connect](#connect), a w twoim panelu w zakładce „Twoje AI”.

Działa na darmowym koncie. Pełne kroki naprawy, tematy nowych stron z liczbami i research są w planie „Dla twojego AI” (109 zł/mies.). Zacznij od [darmowego audytu](https://www.ogarnijseo.pl/audyt).

## License

The documentation in this repository is available under the [MIT License](LICENSE). The ogarnijseo service itself is a hosted product: [terms](https://www.ogarnijseo.pl/regulamin).
