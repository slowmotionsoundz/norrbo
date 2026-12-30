# Norrbo

One-product storefront for a small side brand. Static site, no build step, Vercel or GitHub Pages ready.

**Product:** acupressure mat + pillow set ("spikmatta"), 399 kr, free shipping in Sweden.
**Status:** scaffold only. No checkout, no payments, nothing live, no ad spend.

## Branches

- `main` is production.
- All work happens on a separate branch. This scaffold is on `dev`, opened as a PR for review.

## Run it locally

Any static server works:

```
python3 -m http.server 8080
```

Then open http://localhost:8080.

## Deploy

Static HTML and CSS. On Vercel: import the repo, framework preset "Other", no build command, output directory is the repo root. On GitHub Pages: Settings, Pages, deploy from the `dev` branch, root folder.

## Why this product

Sourced and priced on 30 December 2026. Numbers to re-check before any ad spend.

| | |
| --- | --- |
| Retail anchor in Sweden | Shakti Original spikmatta 559 kr (apotek.se, lowest 447 kr in the last 30 days) |
| Our price | 399 kr |
| Supplier cost, mat + pillow set | 6.70 EUR (Adamanta trade, EU) to 26.69 GBP (Akumata, made in Poland, via Faire) |
| Landed cost at the low end | about 80 kr, plus EU warehouse shipping |
| Contribution at 399 kr, cost 150 kr | 399 minus 100 kr VAT, 150 kr goods, 80 kr shipping, 15 kr payment fee = about 54 kr |
| Contribution at 399 kr, cost 90 kr | about 114 kr |

The margin only works with a supplier in the 80 to 120 kr landed range and shipping under 80 kr. Anything heavier or pricier kills it.

Why it fits the brief: one size, no fit returns, not clothing, not electronics, light parcel, known product category in Sweden (spikmatta has been sold here for decades), and a January audience (sleep, stress, back and neck).

Risks to keep in mind:

- Health claims are regulated. Keep copy to wellbeing, rest and routine. No "cures pain" language.
- Hygiene returns. Swedish distance-selling law gives 14 days regardless, so budget for the occasional return.
- Amazon.se carries cheap mats. The 399 kr position only holds with better presentation and a real brand.

## Next steps

1. Supplier account and a sample. Verify the landed cost and the EU warehouse delivery time to Sweden.
2. Stripe Payment Link for 399 kr, wired to the buy section.
3. Swedish terms, privacy policy and return policy pages (required).
4. Product photos from the supplier, replacing the CSS placeholder visual.
5. Domain and email, then the ad test.
