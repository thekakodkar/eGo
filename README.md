# eGo – Smart electricity timing

**See when electricity is cheap in Finland and save money.**

Live app: **[https://thekakodkar.github.io/ego/](https://thekakodkar.github.io/ego/)**

eGo helps students and households use electricity at the right time — for EV charging, laundry, dishwashers, heating, and more.

---

## Features

| Feature | Description |
|--------|-------------|
| **Now** | Current price in snt/kWh + clear recommendation (use / wait / avoid) |
| **Charge** | Best **4 consecutive hours** to charge + cheapest upcoming slots |
| **24h** | Full next 24 hours as hourly bars + list |
| **Best times** | Typical cheap hours based on the last 7 days |
| **Alert** | Big green banner when the price is low |
| **Language** | English ↔ Finnish |
| **Theme** | Light (default) ↔ Dark |
| **Auto-refresh** | Updates every 3 minutes while the page is open |

Prices are shown in **snt/kWh** (without VAT) from the Nord Pool day-ahead market for Finland (`FI`).

---

## How to use

1. Open the app on your phone or laptop  
2. Check the **Now** tab — is the price green?  
3. Open **Charge** before plugging in your car or starting big appliances  
4. Use **24h** to plan the rest of the day  
5. Use **Best times** to learn the usual cheap hours

**Colour guide**

- 🟢 Green ≤ 6.0 snt/kWh → good time to use electricity  
- 🟡 Yellow ≤ 12.0 snt/kWh → ok if needed  
- 🔴 Red → avoid if possible  

You can change these thresholds in the source code (`GREEN_MAX` / `YELLOW_MAX`).

---

## Tech

- Single-page HTML/CSS/JS (no build step)
- Chart.js for graphs
- Nord Pool public day-ahead prices via a small Cloudflare Worker proxy (CORS)
- Hosted on GitHub Pages

### Proxy

Browser requests to Nord Pool are blocked by CORS, so the app uses a free Cloudflare Worker:

```
https://ego.niraj-kakodkar.workers.dev
```

The worker only forwards `date` + `area` to:

```
https://dataportal-api.nordpoolgroup.com/api/DayAheadPrices
```

---

## Run / host yourself

1. Fork or copy this repository  
2. Enable **GitHub Pages** (Settings → Pages → Deploy from `main` / root)  
3. Optional: deploy your own Cloudflare Worker (see worker code below) and update `PROXY` in `index.html`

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
        headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }
      });
    }

    const target = `https://dataportal-api.nordpoolgroup.com/api/DayAheadPrices?date=${date}&market=DayAhead&deliveryArea=${area}&currency=EUR`;

    try {
      const res = await fetch(target, {
        headers: {
          'Accept': 'application/json',
          'Referer': 'https://www.nordpoolgroup.com/'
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
        headers: { 'Content-Type': 'application/json', 'Access-Control-Allow-Origin': '*' }
      });
    }
  }
};
```

---

## Disclaimer

- Prices are **spot / day-ahead market prices** without VAT, transfer fees, or your supplier’s margin  
- Historical “best times” are a **pattern**, not a guarantee  
- Always check your own electricity contract and local rules  

Data source: [Nord Pool](https://www.nordpoolgroup.com/)

---

## License

MIT – free to use, modify, and share.
