# Price Summary Calculator

A Node.js script that computes a final price after applying a **discount first, then tax on the discounted price** — and returns a structured summary object.

## What it does

- **`calculateDiscount(price, discountPercent)`** — returns the discount amount (in currency, not percent) based on the original price.
- **`calculateTax(priceAfterDiscount, taxPercent)`** — returns the tax amount, calculated on the **discounted** price (not the original price).
- **`calculateFinalPrice(price, discountPercent, taxPercent)`** — applies discount, then tax, and returns the final price.
- **`createPriceSummary(price, discountPercent, taxPercent)`** — main function. Runs the helpers and returns an object with `price`, `discount`, `tax`, and `finalPrice`.

## Calculation order

```
discount = price × (discountPercent / 100)
priceAfterDiscount = price − discount
tax = priceAfterDiscount × (taxPercent / 100)
finalPrice = priceAfterDiscount + tax
```

Tax is always computed on the **discounted price**, never on the original price.

## Requirements

- [Node.js](https://nodejs.org/) installed (any recent LTS version, e.g. v18+)

Check if it's installed:

```bash
node -v
```

## How to run

```bash
node script.js
```

## Expected output

```
{ price: 100, discount: 20, tax: 8, finalPrice: 88 }
{ price: 200, discount: 50, tax: 7.5, finalPrice: 157.5 }
{ price: 50, discount: 0, tax: 5, finalPrice: 55 }
```

## Example walkthrough

For `createPriceSummary(200, 25, 5)`:

| Step | Computation | Result |
|---|---|---|
| Discount amount | 200 × 25% | 50 |
| Price after discount | 200 − 50 | 150 |
| Tax amount | 150 × 5% | 7.5 |
| **Final price** | 150 + 7.5 | **157.5** |

## File structure

```
.
├── script.js     # all logic + sample calls
└── README.md     # this file
```

## Notes

- `discountPercent` and `taxPercent` are passed as plain numbers (e.g. `25` for 25%, not `0.25`).
- `calculateDiscount()` is called in two places — inside `calculateFinalPrice` and inside `createPriceSummary` — so the discount **amount** (not the raw percent number) stays consistent across both the `priceAfterDiscount` calculation and the returned `discount` field.
- To test other values, edit the `console.log(createPriceSummary(...))` lines at the bottom of `script.js`.

## Project URL
https://roadmap.sh/projects/js-price-calculator