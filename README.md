# ARZ Movers website

## Upload to GitHub Pages
1. Create a repository on github.com.
2. Add file > Upload files > upload `index.html` and `README.md`, then Commit.
3. Settings > Pages > Deploy from a branch > `main` / `(root)` > Save.

## Or Cloudflare Pages
Workers & Pages > Create > Pages > connect the repository (no build command, output `/`), or drag and drop the folder.

## Connect the AI chatbot
1. Cloudflare > Workers & Pages > Create Worker, paste `worker.js`, Deploy.
2. Worker Settings > Variables: add secret `AI_API_KEY`; variables `AI_URL` (your provider's chat completions URL), `AI_MODEL`, and `ALLOWED_ORIGIN` (e.g. `https://yourname.github.io`, no path or trailing slash).
3. In `index.html` set `CHAT={endpoint:"https://your-worker.workers.dev"}`.
4. Add a Cloudflare rate-limiting rule and a spending limit with your AI provider. The origin check does not stop scripted abuse.

Never put the API key in `index.html` or commit it to GitHub. Without an endpoint the chat runs in FAQ mode.

## Editable details
In `index.html`:
- `CONFIG`: WhatsApp number, property price ranges, location surcharges, local/cross-emirate route fees, floor fees, VAT, extra service prices, currency rates.
- Text: phone, email, address and map link, hours, licence 941914, payment methods, founding year, move count, services, emirate notes, checklist, FAQ answers (some repeat prices), terms, privacy, testimonials.
- `worker.js`: AI instructions and phone number.

## Sample prices (AED, before VAT)
| Item | Range |
|---|---|
| Studio / 1 BR / 2 BR | 600–1,200 / 900–1,800 / 1,400–2,800 (from moversdubai.ae) |
| 3 BR / 4 BR villa / Office | 2,000–4,000 / 3,500–9,000 / 4,000–12,000 (from moversdubai.ae) |
| 5+ BR villa / Single item | 5,000–12,000 / 200–500 (invented sample) |
| Packing / Dismantling / Assembly | 300–900 / 150–400 / 150–400 (invented) |
| Storage month / Cleaning | 400–1,200 / 300–800 (invented) |
| Heavy items / Unpacking | 200–600 / 200–600 (invented) |
| Route: Dubai area change / between two non-Dubai emirates | +100 / +300 extra (invented) |
| Sharjah / Ajman / UAQ / RAK / Abu Dhabi / Fujairah | 250 / 300 / 400 / 600 / 700 / 700 (invented) |
| No lift, per floor / above floor 10 with lift | 75 / 100 (invented) |

Currency rates per AED (indicative, update regularly): USD .2723, EUR .24, GBP .205, INR 24.

## Check before going live
- Confirm licence, insurance, payment, hours and history claims (copied from moversdubai.ae).
- Confirm all invented prices; packing materials are stated as included.
- Replace sample testimonials with real, permitted ones; have terms and privacy reviewed.
- Test on real phones: calculator, form, WhatsApp links, chat, menu.
