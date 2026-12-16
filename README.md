# eGo – Smart electricity timing

**See when electricity is cheap in Finland and plan charging around it.**

Live app: **[https://thekakodkar.github.io/ego/](https://thekakodkar.github.io/ego/)**

eGo helps students and households use electricity at the right time — EV charging, laundry, dishwashers, heating, and more.

---

## Features

### Now
- Current price in **snt/kWh** with green / yellow / red recommendation
- Big alert when the price is cheap
- **Tonight vs tomorrow** average summary
- Helsinki weather + short tip (e.g. cold → preheat in a cheap window)

### Charge
- Choose duration: **2 / 4 / 6 / 8 hours**
- Optional **“Done by”** time (e.g. ready by 07:00)
- Battery size (kWh) → **estimated cost in €**
- Best consecutive window + savings vs charging now
- Cheapest upcoming 15-minute slots, grouped by date

### 24h
- Line chart of the next 24 hours (today + tomorrow)
- Hourly list with day headers so dates stay clear

### Best
- Typical cheap hours from the **last 7 days** (historical pattern)
- Use this for habits; use **Charge** / **24h** for actual times today

### Settings
- Adjust green / yellow price thresholds
- Enable **browser notifications** when the price turns green
- Preferences saved on the device

### Also
- English ↔ Finnish
- Light (default) ↔ dark theme
- Auto-refresh every 3 minutes while the page is open

Prices are **spot / day-ahead** for Finland (`FI`), without VAT or network fees.

---

## Colour guide

| Colour | Default | Meaning |
|--------|---------|---------|
| Green | ≤ 6.0 snt/kWh | Good time to use electricity |
| Yellow | ≤ 12.0 snt/kWh | OK if needed |
| Red | above yellow | Avoid if possible |

Thresholds can be changed under **Settings**.

---

## How to use (quick)

1. Open **Now** — is the price green? Check tonight vs tomorrow.
2. Open **Charge** — set how many hours you need and when it must be finished.
3. Start charging in that window (manually in your car app / wallbox).
4. Use **24h** to plan the rest of the day.
5. Use **Best** to learn which clock hours are usually cheapest.

eGo does **not** control the car. It tells you *when* to charge; you start charging yourself.

---

## Tech

- Single `index.html` (HTML / CSS / JS), no build step
- [Chart.js](https://www.chartjs.org/) for graphs
- Nord Pool day-ahead prices via a small **Cloudflare Worker** (CORS proxy)
- Weather: [Open-Meteo](https://open-meteo.com/) (Helsinki)
- Hosted on **GitHub Pages**

### Proxy

Browsers cannot call Nord Pool’s API directly (CORS). The app uses:

```text
https://ego.niraj-kakodkar.workers.dev
```

which forwards:

```text
https://dataportal-api.nordpoolgroup.com/api/DayAheadPrices
```

### Minimal Cloudflare Worker

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    const date = url.searchParams.get('date');
    const area = url.searchParams.get('area') || 'FI';

    if (!date) {
      return new Response(JSON.stringify({ error: 'Missing date' }), {
        status: 400,
        headers: {
          'Content-Type': 'application/json',
          'Access-Control-Allow-Origin': '*'
        }
      });
    }

    const target =
      `https://dataportal-api.nordpoolgroup.com/api/DayAheadPrices` +
      `?date=${date}&market=DayAhead&deliveryArea=${area}&currency=EUR`;

    try {
      const res = await fetch(target, {
        headers: {
          Accept: 'application/json',
          Referer: 'https://www.nordpoolgroup.com/'
        }
      });
      const body = await res.text();
      return new Response(body, {
        status: res.status,
        headers: {
          'Content-Type': 'application/json',
          'Access-Control-Allow-Origin': '*',
          'Cache-Control': 'public, max-age=120'
        }
      });
    } catch (e) {
      return new Response(JSON.stringify({ error: e.message }), {
        status: 502,
        headers: {
          'Content-Type': 'application/json',
          'Access-Control-Allow-Origin': '*'
        }
      });
    }
  }
};
```

If you fork the project, deploy your own worker and set `PROXY` at the top of `index.html`.

---

## Host it yourself

1. Fork or copy this repository
2. GitHub → **Settings → Pages** → Deploy from `main` / root
3. Optional: your own Cloudflare Worker + update `PROXY`

Site will be available at:

```text
https://YOUR-USERNAME.github.io/ego/
```

---

## Disclaimer

- Prices are market day-ahead prices **without** VAT, transfer fees, or supplier margin
- Historical “Best” hours are a **pattern**, not a forecast for today
- Always check your own contract and local rules
- This app does not control vehicles or chargers

Data: [Nord Pool](https://www.nordpoolgroup.com/) · Weather: [Open-Meteo](https://open-meteo.com/)

---

## License

MIT – free to use, modify, and share.
