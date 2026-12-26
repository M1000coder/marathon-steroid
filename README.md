# 🏃 Marathon Steroid

**Pace, fuel and finish time without the wall.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for runners and marathon trainees who want the number now, not another account.

![Marathon Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/marathon-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Pace per km** (min/km)
- **Finish from pace** (hours)
- **Split 10k** (minutes)
- **Carb loading** (g/day)
- **Gels needed** (gels)
- **Fluid needed** (litres)
- **Weekly mileage build** (km)
- **VO2 pace guide** (km/h)
- **Calories race** (kcal)
- **Taper reduction** (km)
- **Shoe life left** (km)
- **Race cost total** (€)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
