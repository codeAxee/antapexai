# AntapexAI SEO research and plan

Date: 29 Nov 2026. Scope: https://codeaxee.github.io/antapexai/ (home), /antapexai/desktop/ (new), and the GitHub repo codeAxee/antapexai.

Method: web searches for the target phrases on 29 Nov 2026 (US results), plus a read of what the ranking pages do. No paid keyword tool was used, so volumes below are relative (high / medium / low), not numbers. Treat them as direction, not data.

## 1. Who ranks now

| Query | What ranks (29 Nov 2026) | Notes |
|---|---|---|
| offline AI chat app Android / local LLM on phone | Play listings (Atomic Chat, "Local AI Offline Chatbots", "On-Device AI Local LLM"), many iOS apps (Local LLM, OfflineAI, Locally AI, Secret AI, Private LLM), GitHub repos (OfflineLLM, SmolChat), roundups (itsfoss "Android on-device AI") | Crowded with Play/App Store pages. Roundup articles are the realistic way in (get listed), not outranking Play. |
| run AI locally on Windows laptop / local AI app Windows | Guides (Windows Central, Corsair, freeCodeCamp, DataCamp, MIT Tech Review, Notebookcheck, NVIDIA blog), tool sites (LM Studio, Ollama, Jan, GPT4All) | Very competitive head terms owned by big publishers and established tools. |
| offline ChatGPT alternative | Tool sites and listicles (LM Studio, Jan, GPT4All, AlternativeTo pages) | High competition. AlternativeTo listing is the cheapest foothold. |
| AI calorie counter from photo offline | Mostly cloud apps (KiloTrack, BiteSage, SnapCalorie, KKAL, kalcam); only one iOS app (Boba) clearly does on-device photo analysis | Real gap on Android/Windows: few results actually do the analysis locally. Good long-tail. |
| phone uses local LLM on PC over Wi-Fi | Small apps (LM Mini for LM Studio on iOS, LMSA for Android, Off Grid, LLM Local Client), dev.to posts | Low competition, clear intent, and AntapexAI does exactly this (pairing + sync). Best long-tail cluster. |
| on-device image generator | Mixed: Draw Things (iOS), Stable Diffusion guides, Local Dream (Android) | Medium competition; win only with specific long-tail. |
| Urdu / Hindi AI offline | Few relevant pages; mostly online translators | Low volume, low competition. Only claim what is true (the Ask agent reads Urdu script; image prompts "in any language" on the phone). Not used as a primary keyword. |

## 2. What competitors' pages do well

- **LM Studio**: one clear promise above the fold, a big OS-detected download button, system requirements next to the button, model names everywhere (Qwen, Llama, Gemma), docs pages that rank for long-tail "how to" queries.
- **Jan**: "open-source ChatGPT alternative that runs 100% offline" in the title/H1; strong GitHub README with screenshots, badges, download table per OS; a docs site with many indexable pages.
- **Ollama**: very short home page; wins on brand + GitHub stars + backlinks from every tutorial. Not copyable for a new product.
- **PocketPal / Private LLM**: store-first; privacy and "no internet" in the first line; model lists; FAQ-style copy that matches questions people search.
- Common pattern: the exact phrase people search ("run LLMs locally", "offline", "private") in title, H1 and the first paragraph; screenshots with descriptive alt text; FAQ blocks; a strong README because GitHub pages rank well for "<tool> github".

## 3. Keywords chosen

**Home page** (https://codeaxee.github.io/antapexai/)
- Primary: **offline AI chat app for Android**
- Secondary: private AI assistant no account, local LLM on phone, AI that runs on your phone offline, use phone with laptop AI over Wi-Fi.
- Title: "AntapexAI: Offline AI Chat for Android, Local AI on Windows" (58 chars).

**Desktop page** (https://codeaxee.github.io/antapexai/desktop/)
- Primary: **run AI locally on your Windows laptop**
- Secondary: local AI app for Windows, offline ChatGPT alternative for Windows, on-device image generator Windows, AI calorie counter from photo offline, phone uses laptop AI.
- Title: "Run AI Locally on Your Windows Laptop | AntapexAI Desktop" (57 chars).

**Sections**: features = offline AI chat app for Android; laptop = run AI locally on Windows; videos = AntapexAI walkthrough; pairing = use your phone with your laptop's AI; FAQ = question-form queries (is it free, does it need internet, Windows protected your PC).

**Long-tail terms we can realistically win** (low competition, true for the product)
- use Android phone with local AI on PC over Wi-Fi / USB
- offline AI chat Android no account no login
- local AI calorie counter from food photo (Windows / no cloud)
- local AI app Windows with phone sync
- antapax terminal chat / AntapexAI Desktop (brand terms: win these first)
- Qwen3-4B Windows app offline / Qwen3 on Android offline
- "Windows protected your PC" AntapexAI (support query once people install it)

## 4. Applied on the site

- Unique title, meta description and canonical per page; robots meta allows large image and video previews.
- One H1 per page, H2 per section, H3 for cards; primary keyword in title, H1 and first paragraph, written naturally.
- Descriptive file names for images and videos (e.g. `antapexai-desktop-image-generator-windows.webp`, `antapexai-pair-phone-with-laptop.mp4`) and descriptive alt text.
- Internal links: nav anchors, home ↔ /desktop/, "Back to home", footer links, #desktop anchor kept for the phone app.
- Open Graph + Twitter cards with a new 1200×630 image (`img/antapexai-og-1200x630.jpg`).
- JSON-LD (`@graph`): Organization (CodeAxee), WebSite, SoftwareApplication for the Android app (Android, price 0, Play URL) and for AntapexAI Desktop (Windows, downloadUrl), FAQPage matching the visible FAQ, VideoObject for each walkthrough, BreadcrumbList on /desktop/.
- `sitemap.xml` with image and video sitemap fields; `robots.txt` pointing to it.
- Favicon set (`favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, 192/512 icons) and `site.webmanifest`.
- Core Web Vitals: WebP screenshots under 50 KB each with width/height set; fonts subset to WOFF2 (~18 KB each), two preloaded; CSS inline, one small inline script at the end; videos use `preload="none"` and only load sources when scrolled near; no third-party requests at all.
- `lang="en"` on every page.
- Not done on purpose: no keyword-stuffed doorway pages. Only one sub-page (/desktop/) was added because it has its own substantial content (install, first run, pairing, terminal, privacy, FAQ). An "/offline-ai-chat-android/" page was considered but would mostly repeat the home page; revisit once the Android app has more to document.

## 5. Search engine submission plan (for the owner)

**Google Search Console**
1. Add a URL-prefix property for `https://codeaxee.github.io/antapexai/`.
2. Choose "HTML tag" verification and paste the tag into `index.html` where the comment `<!-- <meta name="google-site-verification" ... -->` is (uncomment, replace the token). Push, then click Verify.
3. Sitemaps → submit `https://codeaxee.github.io/antapexai/sitemap.xml`.
4. URL Inspection → "Request indexing" for `/antapexai/` and `/antapexai/desktop/`.
5. Check Enhancements (FAQ, Videos) and Page experience after 1–2 weeks.

**Bing Webmaster Tools** (also feeds DuckDuckGo, Yahoo, Ecosia)
1. Import from Search Console (fastest), or verify with the `msvalidate.01` meta tag (placeholder comment is in the head).
2. Submit the same sitemap.
3. IndexNow: generate a key in Bing Webmaster Tools, add the key file `<key>.txt` to the repo root later, then ping `https://www.bing.com/indexnow?url=https://codeaxee.github.io/antapexai/&key=<key>` after each update.

**Free, realistic backlinks**
- Google Play listing: set the "Website" field to `https://codeaxee.github.io/antapexai/` (strong, relevant link).
- Games hub `codeaxee.github.io/games/` (repo codeAxee/games, tools/build.py): add an "Apps: AntapexAI" card linking to the site.
- GitHub: repo description + website field + topics (see REPO_SETTINGS.md); a good README ranks for "AntapexAI github".
- Product Hunt launch (desktop + phone pairing angle).
- Show HN post ("Show HN: AntapexAI – use your laptop's local LLM from your Android phone"); HN rewards a clear technical write-up.
- AlternativeTo: list AntapexAI as an alternative to LM Studio, Jan, ChatGPT and PocketPal.
- Uptodown: add the Android app (the games are already pending there).
- Reddit: the owner's account is banned, so skip it. Communities like r/LocalLLaMA only if the owner wants someone else to post from their own account, and within those communities' rules.
- itch.io is for games; not relevant here.

**Timelines (honest)**
- New pages on github.io usually get crawled within days once submitted, but indexing can take 1–4 weeks.
- Brand queries ("AntapexAI", "AntapexAI Desktop", "antapax") should rank first within weeks.
- Long-tail terms in section 3 may take 1–3 months and depend on backlinks.
- Head terms ("offline AI chat app", "run AI locally on Windows") are dominated by big publishers and established tools; ranking on page 1 for them is unlikely in the short term. There is no way to promise a quick #1.

## Sources

- [Atomic Chat on Google Play](https://play.google.com/store/apps/details?id=chat.atomic.app)
- [OfflineLLM on GitHub](https://github.com/jegly/offlinellm)
- [itsfoss: Android on-device AI](https://itsfoss.com/android-on-device-ai.md)
- [Windows Central: running AI locally on a laptop](https://www.windowscentral.com/artificial-intelligence/local-ai-windows-laptop-3-easy-steps-how-to)
- [DataCamp: run LLMs locally](https://datacamp.com/tutorial/run-llms-locally-tutorial)
- [Notebookcheck: offline AI on your laptop](https://notebookcheck.net/Your-own-ChatGPT-offline-AI-without-the-cloud-on-your-laptop.1341872.0.html)
- [Corsair: run a local LLM on Windows](https://www.corsair.com/explorer/diy-builder/how-tos/how-to-run-a-local-llm-on-windows-no-cloud-required/)
- [Decrypt: running a local open-source model](https://decrypt.co/348129/running-your-own-local-open-source-ai-model-easy-heres-how?rand=52368)
- [Boba: Local AI Calorie Tracker (App Store)](https://apps.apple.com/app/id6762167487)
- [KiloTrack on Google Play](https://play.google.com/store/apps/details?id=com.kilotrack)
- [dev.to: use Ollama from your Android phone](https://dev.to/techmitten/how-to-use-ollama-from-your-android-phone-in-2026-private-local-ai-622)
- [Ollama Local AI on Google Play](https://play.google.com/store/apps/details?id=com.llmproxy)
