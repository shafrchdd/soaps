# SoapFlow ERP 2.0

Premium, mobile-first, offline soap distribution management PWA.

## Modules
- Dashboard with daily sales, collections, outstanding, stock alerts and a 7-day sales chart.
- Customer directory with phone, area/route, address and credit limit.
- Product catalogue with SKU, unit, selling price, purchase cost, minimum stock and inventory valuation.
- Customer-specific, product-level percentage or fixed-per-unit discount rules.
- Order entry with multiple products, automatic discounts, partial/full/credit payment, stock deduction and printable invoice.
- Stock movements for opening inventory, received stock, returns, damage and corrections.
- Collections by cash, UPI, bank transfer or other; customer ledger with running balance.
- Reports for sales, discounts, collections, stock value, best sellers and payment methods; CSV export.
- Full JSON backup and restore; PWA shell cached for offline opening.

## Install
1. Open the GitHub Pages URL over HTTPS in Chrome.
2. Open once while online so the service worker can cache the app.
3. Use Chrome menu → Install app / Add to Home screen.

## Data & privacy
This is a single-device, offline-first app. Business records are stored in IndexedDB in the browser profile on that device. It does not sync to other devices. Export a JSON backup regularly and keep it somewhere safe. Clearing browser site data or uninstalling/resetting the browser may erase local records.

## Notes
- No external runtime libraries or backend are required. The interface uses a system font fallback if web fonts are unavailable.
- Test the workflow with sample data and verify backup/restore before using it for live accounts.
- GST invoicing, supplier purchase bills, multi-user access and cloud synchronization are not included in this offline edition.
