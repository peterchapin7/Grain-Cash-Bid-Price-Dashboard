# Grain Cash Bid Price Dashboard (Grant Park Bid Board)

Ranks 12 elevators around Grant Park, IL by what each one actually pays per bushel delivered: CBOT futures + each elevator's basis, minus that elevator's own shrink, drying, storage, hauling, and checkoff. It also compares storing grain against selling at delivery.

## Live project (no login needed)

- **GitHub Pages:** https://YOUR-USERNAME.github.io/Grain-Cash-Bid-Price-Dashboard/
- **Claude artifact (live futures):** https://claude.ai/artifact/CxS4ULt4wFHobj9Kf7ZUer

## Futures prices: no API key needed

Live CBOT futures load only inside Claude through my personal data connection, which can't be shared. Everywhere else, the board uses a built-in reference price so it works immediately:

| Contract | Reference price | As of |
|---|---|---|
| Corn, March 2027 | $4.46 | Dec 11, 2026, 11:11 AM CT |
| Soybeans, March 2027 | $12.67 | Dec 11, 2026, 11:24 AM CT |

To use today's price, type it in **"Or type a futures price"**. Current quotes:
- Corn: https://www.cmegroup.com/markets/agriculture/grains/corn/quotes
- Soybeans: https://www.cmegroup.com/markets/agriculture/oilseeds/soybean/quotes

## How to test it (2 minutes)

1. Open the GitHub Pages link above. The ranking loads with example basis values.
2. Change **Corn moisture %** or type a basis (in cents, e.g. `-27`) for any elevator. The ranking updates.
3. Click **Store, sell later** to compare holding grain against selling at delivery.
4. Scroll to **What your settlements show** to see the board reproduce two real settlement checks (within 2¢ and 7¢).

## Files

- `index.html` — the full dashboard (single file, no build step)

## Process evidence

Claude chat history: https://claude.ai/share/fb79f32b-7364-4e25-9266-b6b704765641
