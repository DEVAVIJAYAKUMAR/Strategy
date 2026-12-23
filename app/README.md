# Strike Board – Local-first personal trading workstation

## Run
Requires Node.js 20+.

```bash
npm install
npm run dev
```

Open the localhost URL shown by Vite. For an Android phone on the same Wi-Fi, use the network URL printed by Vite. For production/offline PWA testing:

```bash
npm run build
npm run preview
```

PWA installation requires HTTPS or localhost. Each device has its own IndexedDB database; use JSON export/import to move data between devices.

## GitHub Pages deployment
Enable GitHub Pages for this repository in Settings > Pages and select GitHub Actions as the source. After that, changes to `app/` on `main` deploy automatically to [GitHub Pages](https://devavijayakumar.github.io/Strategy/). The workflow builds the app with its project-page asset path.

## CSV format
Required columns (case-insensitive): `datetime,open,high,low,close,volume`. `timestamp`, `time`, `date`, `o`, `h`, `l`, `c`, `vol` are also accepted. Timestamps may be ISO date/time or Unix seconds/milliseconds.

## Implemented
- Responsive dark trading workstation for desktop and mobile.
- NIFTY 50 and SENSEX index datasets.
- Candlestick charts with timeframe aggregation.
- CSV import and local IndexedDB persistence.
- Chart drawings: horizontal line, rectangle, trendline, Long RR and Short RR. Click entry, stop-loss, target for RR; click two points for rectangle/trendline.
- Replay play/pause, step, timeline, speed, save and resume sessions.
- Separate CE and PE premium chart panels with individual CSV imports and index-timestamp cutoff synchronization.
- Paper trades with long/short, entry, stop, target, quantity, brokerage and realized P&L.
- During replay, stop/target fills are simulated from candle high/low; if both are touched in one candle, stop-loss is assumed first (conservative assumption).
- Trading journal.
- Full JSON backup export and restore.
- PWA service worker configuration.

## Important limitations
- Initial chart candles are synthetic demo data. Import actual historical CSV before analysis.
- CE/PE charts require their own premium candle CSV files. The app does not fetch live option-chain data.
- Index/premium synchronization filters premium candles to the selected index replay timestamp. It does not invent missing bars.
- Drawings are created by chart clicks; drag-to-edit handles are not included in this build.
- Brokerage is entered as a single estimated round-trip charge per paper position; configure it to match your assumptions.
- This is a paper-trading and charting tool, not a broker-connected execution platform or financial advice.
- Browser storage is local to the origin/device and can be deleted by clearing site data. Export backups regularly.
