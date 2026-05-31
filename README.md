# meeting-cost

> A live ticker showing how much money your meeting is costing — right now.

```
   $1,247.83
   ──────────
   burning…
```

One HTML file. No build, no dependencies, no analytics, no cookies. Open it,
type how many people are in the room and the average salary, hit Start.
Watch the number go up.

## Use

Open `index.html` in any browser. Or host it anywhere static (GitHub Pages,
Netlify, Vercel, your fridge).

```bash
git clone https://github.com/stix2112333-stack/meeting-cost
cd meeting-cost
open index.html
```

## How the math works

```
rate_per_second = (attendees × avg_salary) / 2080 hours / 3600 sec
```

Default assumes 2080 working hours per year (40h × 52w). Salary is fully
loaded (i.e. just type the number you want to terrify the room with).

## Why

Because every recurring "quick sync" is a transfer of money from the company
to nobody. Visualization is the first step to elimination.

## Deploy in 30 seconds

GitHub Pages:

```bash
# Settings → Pages → Source: deploy from main → / (root)
# Then: https://YOUR_USERNAME.github.io/meeting-cost
```

## License

MIT.
