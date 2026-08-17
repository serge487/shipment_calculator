# Shipment Calculator

A Windows desktop app for import cost, landed-price, and profit calculations —
built for internal business use, at zero cost, no license or subscription.

## What it does

- **A. Line items** — add one or many products to a shipment (description, quantity,
  unit of measure, unit price). Each row's line total is calculated automatically.
- **B. Import fees** — Freight/shipping, Insurance, Customs duties, VAT/import tax,
  and Clearance & broker fees, entered separately so nothing gets mixed up.
- **C. Trade terms** — FOB and CIF are both editable and stay in sync automatically
  (type either one, or type Freight/Insurance and watch CIF update).
- **Currency** — optional. If you buy in one currency and sell in another, pick both
  and enter the exchange rate; every total is then shown in both currencies.
- **D. Selling price** — type your profit margin % (a negative number is allowed, for
  a planned loss) and the selling price, per-unit price, and Gain/Loss are calculated
  instantly.
- **Print** — produces a clean, paginated report with the full item list, cost
  breakdown, trade terms, currency conversion, and selling price — suitable to hand
  to a business owner, accountant, or customs broker.

## Formulas

| Field | Formula |
|-------|---------|
| **Items total** | Sum of every line item's (quantity × unit price) |
| **FOB** | Foreign port price (editable; defaults to the items total) |
| **CIF** | FOB + Freight + Insurance *(Cost, Insurance, Freight — the standard trade-term definition)* |
| **CIF − freight − insurance** | Cancels back out to FOB |
| **VAT / import tax amount** | (CIF + Customs) × VAT % / 100 *(VAT is entered as a %, applied to the dutiable value — the common customs convention)* |
| **Landed cost at depot** | CIF + Customs + VAT amount + Clearance |
| **Landed cost (local currency)** | Landed cost at depot × exchange rate |
| **Selling price** | Landed cost (local currency) × (1 + profit % / 100) |
| **Gain / Loss** | Selling price − Landed cost (local currency) |

When a shipment has more than one line item, the printed report also allocates the
shared costs (freight, insurance, customs, VAT, clearance) across each item in
proportion to its share of the total goods value, so every product gets a fair
per-unit landed cost and selling price.

## Run locally (development machine)

```bash
dotnet run
```

## Build a standalone .exe to share with someone else

This produces a single `.exe` that runs on any Windows 10/11 PC — **no .NET
install required** on that machine, no installer, nothing to configure.

```bash
dotnet publish -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true
```

The output folder will be:

```
bin\Release\net8.0-windows\win-x64\publish\
```

It contains `ShipmentCalculator.exe` plus a handful of small native runtime DLLs
that Windows requires alongside it — copy/zip the **whole folder**, not just the
`.exe` on its own, or the app may fail to start on the other PC.

### Sharing it with someone (e.g. a business owner for testing)

1. Zip the entire `publish` folder (right-click → "Send to" → "Compressed (zipped)
   folder" on Windows).
2. Send the zip however is convenient: email attachment, USB drive, WeTransfer, a
   shared drive/OneDrive link, etc.
3. On the other PC, they extract the zip and double-click `ShipmentCalculator.exe`
   to run — no installation, no admin rights, no internet connection needed.

> Note: since the file isn't digitally signed, Windows SmartScreen may show a blue
> "Windows protected your PC" warning the first time it's opened. Click **More
> info → Run anyway**. This is normal for small, unsigned internal tools and does
> not mean anything is wrong with the app.

### Printing / Save PDF

- **Print** opens a preview. From there you pick a printer Windows already knows
  about on *this* PC.
- A printer that works on other PCs is **not** automatically available here — add
  it under **Settings → Bluetooth & devices → Printers & scanners → Add device**.
- **Save PDF** always works without a physical printer (uses Microsoft Print to
  PDF). Email/USB that file and print it from any other machine.
