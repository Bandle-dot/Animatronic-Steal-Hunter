# 🎄 Animatronic Steal Hunter

**A dark-mode treasure-hunting app for animated Christmas figures — built by a collector, for collectors.**

Animatronic Steal Hunter searches eBay, Etsy, Amazon, Google Shopping, Mercari, Poshmark, and Walmart for animated/singing/dancing Christmas figures (Gemmy, Telco, Hallmark, vintage and modern pieces), and always counts **price + shipping together as one total** — because a "$40 snowman" with $35 shipping is not a $40 snowman.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![GUI](https://img.shields.io/badge/GUI-pygame-black) ![License](https://img.shields.io/badge/License-MIT-green)

> 📸 **Tip:** run the app, take a screenshot, save it as `screenshot.png` next to this README, and uncomment the line below to show it here.
> <!-- ![Screenshot](screenshot.png) -->

---

## ✨ Summary

Hunting rare animatronics used to mean refreshing eBay at midnight, guessing at shipping costs, and clicking through listings one by one. This app does the sweeping for you:

- **One search bar** for keywords or exact wording — or hit **★ FIND ALL ANIMATRONICS** and let the built-in collector vocabulary (Snow Miser 2-song spinners, Frosty spinners, "French" versions, Telco, tap-dancing snowmen, "with box," RARE, and dozens more) sweep every site for you.
- **Total-price filtering** — set a budget and listings only count if *price + shipping* fits. Unknown shipping never sneaks past a budget.
- **Condition, video, and website checkboxes** so you only see what you'd actually buy.
- **Rich result cards** — photo, seller + rating, condition, video badge, rarity badge, price, shipping, and the all-important total.
- **A full inspector** — click any card to see every photo in the gallery, watch listing videos *inside the app*, read the description, then open the listing in your browser or copy its link.

It's a single `.py` file with a pygame GUI. Dark mode only, obviously. 🌙

## 🚀 Quick start

### Requirements

- **Python 3.10+** (tested on 3.13)
- An internet connection (for searching)
- That's it — required libraries install automatically on first run

### Run it

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPO.git
cd YOUR-REPO
python animatronic_steal_hunter.py
```

> On some systems use `python3` instead of `python`.

On first launch the app auto-installs anything missing (pygame, requests, beautifulsoup4, Pillow) plus two optional helpers: `curl-cffi` (browser-like TLS that helps get past 403/500 bot blocks) and `opencv-python-headless` (plays videos inside the app window). If the optional ones fail, the app still runs.

Want to install everything manually instead?

```bash
python -m pip install pygame requests beautifulsoup4 Pillow curl-cffi opencv-python-headless
```

### Dev checks (built in)

```bash
python animatronic_steal_hunter.py --selftest   # 19 logic checks, no GUI/network
python animatronic_steal_hunter.py --smoke      # draws a few frames to check for crashes
```

## 🕹️ How to use

1. **Pick your websites** (sidebar checkboxes) — eBay, Etsy, Amazon, Google Shopping, Mercari, Poshmark, Walmart.
2. **Type keywords** like `gemmy frosty spinning snowflake`, or tick **Exact wording** — or press **★ FIND ALL ANIMATRONICS** to sweep everything with the collector word list.
3. **Set a max TOTAL price** (price + shipping, USD). Leave blank for no limit.
4. **Optional:** enter a ZIP/postal code or change the ship-to place (no ZIP needed).
5. **Filter** by condition (New / Like New / Good / Fair / Parts / Unknown — only checked ones show) and video (must have / either / hide video listings).
6. **Sort** by checking any combination: Lowest Total (default), Smart Score, Newest, Biggest Discount. Fine-tune with the Smart Score sliders, max-listing-age, and discount-baseline (median / 75th percentile) settings.
7. **Click a card to inspect it** — browse all photos, play videos in-app, then **Open in browser** or **Copy link** to buy.
8. If a site comes up empty, check the **WEBSITE REPORT** in the results pane, or press **🔌 Test website connections** to diagnose each site separately.

Sold and ended listings are badged (**SOLD** / **ENDED** / **SOLD?**), sink to the bottom, and can be hidden entirely — but their final price and full photo gallery are still shown when the page provides them.

## 🔌 Optional: API keys (free)

The app scrapes by default. If a marketplace blocks scraping, paste a free API key in the **Advanced** panel and it will use the official API first, scraping only as a fallback:

| Site   | Key needed                          |
|--------|-------------------------------------|
| eBay   | Client ID + Client Secret           |
| Etsy   | API key                             |
| Google | API key + Programmable Search ID (CX) |

Keys and all your settings save locally next to the script in `animatronic_steal_hunter_settings.json` — **don't commit that file to GitHub** (it can contain your keys). A `.gitignore` entry is recommended.

## 📊 How well does it work?

Pretty well — this is the tool the author actually uses to hunt:

- ✅ **It finds things.** Keyword searches and Find-All sweeps return real listings across multiple sites in one go, instead of tab-hopping between marketplaces.
- ✅ **It caught real listings** like a Gemmy North Pole Productions hip-swaying Santa on Amazon/eBay, Telco figures, and vintage spinners that single-site searches bury.
- ✅ **Prices and photos fill in automatically.** Listings that arrive bare from web search get "enriched" in the background — real price, shipping, seller, condition, full photo gallery, and videos pulled from each listing page. Amazon listings now arrive with photo + price right on the card.
- ✅ **Sold vs. ended is handled honestly.** Seller-ended listings (not sold!) are labelled ENDED, truly sold ones SOLD, and both sort below anything you can actually buy.
- ✅ **Self-test passes 19/19** and the smoke test draws cleanly; the parser has been regression-tested against live Amazon/eBay pages, including their layout quirks and bot-stub pages.

Honest caveats (marketplaces fight scrapers, so this is normal):

- Sites occasionally serve a captcha/403/JS-only page — the app automatically falls back to web search restricted to that site's real listing pages, and the Website Report tells you exactly what each site did.
- Price/shipping are only as good as what the listing page publishes; if shipping is unknown the total shows "?" and (by design) won't pass a set budget.
- Heavy Find-All runs take a bit — that's hundreds of searches and page fetches. Let it cook. ☕

## 🛠️ Under the hood

- **Single file:** `animatronic_steal_hunter.py` (~3,300 lines) — GUI, fetchers, parsers, scoring, and video player, no project scaffolding.
- **Access strategy:** official APIs when keys are provided → direct scraping → site-restricted web-search fallback (Yahoo/Bing/DuckDuckGo), all in `fetch_source`.
- **Anti-block measures:** `curl-cffi` Chrome TLS impersonation, rotating user-agents, polite delays, one retry on Amazon's intermittent stub pages, and a mobile-page retry when Amazon's desktop page refuses to load.
- **Enrichment:** a background worker fills in missing price/photo/shipping/seller/condition/gallery/videos per listing, fairly round-robin across websites so one noisy site can't starve the others.
- **Scoring:** Smart Score weights price, condition, video, newness, and discount vs. the result median (or 75th percentile) — adjustable with sliders.
- **Video:** direct mp4/webm/mov files download and play inside the app (OpenCV); YouTube/Vimeo embeds open in your browser.

## 📁 Files

| File | What it is |
|---|---|
| `animatronic_steal_hunter.py` | The whole app. This is the one you run. |
| `animatronic_steal_hunter_settings.json` | Created next to the script after first run; holds settings + optional API keys. **Do not commit.** |
| `README.md` | This file. |

## ❓ FAQ

**It found nothing — now what?**
Loosen the filters (condition/price/video), try 🔌 Test website connections, and check the Website Report. If a site is bot-blocking you, add its free API key in Advanced.

**Why does a total show "?"?**
Shipping wasn't published on the listing page, so the total genuinely can't be known. Open the listing to check — and note unknown shipping never passes a set budget, on purpose.

**Is scraping allowed?**
You're responsible for following each site's terms of service and local law. The app is for personal collecting use; be kind to the servers (it already rate-limits itself).

## 🤝 Contributing

Collector knowledge is welcome — especially new brands, indicator words for Find-All mode, and site-layout fixes when a marketplace inevitably redesigns again. Open an issue or PR.

## 📜 License

MIT — do whatever you like, no warranty. Happy hunting! 🎅

---

## 💻 About this code (the honest bit)

This project is **vibe-coded**: built iteratively by a human collector directing an AI coding assistant — idea by idea, bug report by bug report ("the preview is a grocery photo," "that one wasn't sold, it was ended"), with lots of live testing against real listings in between. It's a tool made by someone who loves old animatronics and wanted a better way to find them, not a corporate product. Expect charm, dark mode, and the occasional delightful quirk — and pull requests are absolutely welcome.
