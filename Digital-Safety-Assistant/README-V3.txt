DIGITAL SAFETY ASSISTANT — V3 FINAL

Design: Premium light blue/white interface.

V3 improvements: 
- Senior Citizen Mode: larger text and controls; preference is saved locally.
- Scam Learning Simulator: three fictional scenarios with explanatory feedback.
- Offline Learning Mode: service worker caches the core site files after a successful online visit.
- PWA manifest with 192px and 512px app icons.
- All V2 HTML sections and their IDs are retained in the V3 page.

Files:
- index.html: website structure
- style.css: responsive styling
- script.js: interactions and learning features
- manifest.webmanifest: install metadata
- service-worker.js: offline caching
- icons/: PWA icons

Run locally: open the folder in VS Code and use Live Server. For deployment, upload the folder contents to Netlify. HTTPS is required for service workers; Netlify provides HTTPS for deployed sites.

Offline test: open the deployed website once while online, wait for the offline status to report that the cache is ready, then disconnect from the internet and reopen the site. Some browser speech voices and external links may still need internet.

Privacy: notes, preferences and learning data use browser LocalStorage where applicable. Do not enter OTPs, passwords, bank details or other sensitive information. The suspicious-message checker and simulator are educational aids, not guaranteed AI fraud detection or emergency services.

Before replacing the live site, test all sections on a phone and laptop and keep the original V2 ZIP as backup.
