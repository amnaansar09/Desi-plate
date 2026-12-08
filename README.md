# Desi Plate

A calorie, macro and micronutrient counter built for Pakistani and Indian food: biryani, pulao, nihari, karahi, broast, desi pizza, rotis, chai and more.

Everything lives in one file, `index.html`. Open it in any browser; no build step or server is needed.

## Features

- **Goals:** lose weight, gain muscle, improve strength or stay healthy, with BMI (South Asian cut-offs), BMR, NEAT, exercise and TEF worked out for the standard man (5′10″, 70 kg) and woman (5′2″, 60 kg) or your own numbers.
- **Health conditions:** type 2 diabetes, high blood pressure, high cholesterol, fatty liver, pancreatitis, osteoporosis, anaemia, dehydration and food poisoning each adjust the daily targets and flag unsuitable dishes.
- **43 dishes** calculated from full-pot recipes, counting oil, ghee and meat fat. Standard servings: rice 200 g, chicken and meat 150 g, other dishes 200 g, breads and drinks per piece or cup.
- **Today at a glance:** calorie and macro rings, room left on sodium, saturated fat, sugar and cholesterol, and where the day's calories came from.
- **Daily habits:** water glasses with in-page reminders, step count with steps left, and intermittent fasting timers (16:8, 14:10, 18:6, 20:4, OMAD, roza, 5:2).
- **Plate photos:** take a photo with the live camera or upload one; Claude names each dish, estimates the grams, and you confirm before anything is logged.
- **Barcodes:** scan live with the camera, upload a photo, or type the number. Products are looked up in [Open Food Facts](https://world.openfoodfacts.org); anything not listed is saved once from its nutrition label (photographed or typed).

## Photo reading setup

Reading plate photos and nutrition labels uses Claude.

- **Inside Claude (as a Claude artifact):** works with your Claude account. Nothing to set up.
- **Anywhere else (GitHub Pages, a local file):** open **Dishes → Photo reading setup** and paste your own Anthropic API key from console.anthropic.com → Settings → API keys. Set a monthly spend limit there; each photo costs roughly 2–5 US cents.

The key is saved only in that browser's local storage and is sent only to Anthropic. **Never commit an API key to this repository.**

The camera needs the page to be served over HTTPS (GitHub Pages is) and your permission when the browser asks.

## Where data is kept

Your goal, today's plate, water, steps and saved products are stored in the browser's local storage only. Photos go to Anthropic only when you ask for one to be read, and barcode numbers go to Open Food Facts for lookup.

## Accuracy

Dish values are recipe-based estimates (about ±15%); restaurant versions vary. This is a planning tool, not medical advice. Check with your doctor before fasting or changing your diet if you take medicine for diabetes, blood pressure, liver or pancreas problems.
