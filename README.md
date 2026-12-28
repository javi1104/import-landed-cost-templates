# Import Landed Cost Allocation Templates (CSV / Excel / Google Sheets)

Plain, ready-to-use spreadsheet templates and math formulas for small importers and Shopify/Amazon brands calculating **per-SKU landed unit cost** across mixed ocean or air shipments.

## Why single-rule freight spreadsheets misprice bulky SKUs

Most basic landed cost sheets divide the entire freight bill by **FOB dollar value** or **unit count**. On a mixed shipment, that distorts unit margins:

- **Bulky, low-FOB items** (mugs, packaging, plastic organizers, furniture parts) take up 50% of the container volume (CBM) while representing 12% of the invoice value. Dividing ocean freight by FOB value makes them look 20% to 35% cheaper than reality.
- **Compact, high-FOB items** (electronics, sensors, precision hardware) end up subsidizing the freight of bulky SKUs.

### Standard multi-rule allocation formulas

1. **Ocean Freight & Drayage (split by CBM volume)**:
   ```text
   SKU_Ocean_Share = Total_Ocean_Freight * (SKU_Total_CBM / Shipment_Total_CBM)
   ```
2. **Air Express / Air Freight (split by chargeable weight kg)**:
   ```text
   Volumetric_Weight_kg = (Carton_L_cm * Carton_W_cm * Carton_H_cm) / 5000
   Chargeable_Weight_kg = MAX(Actual_Gross_Weight_kg, Volumetric_Weight_kg)
   SKU_Air_Share = Total_Air_Freight * (SKU_Chargeable_kg / Shipment_Chargeable_kg)
   ```
3. **Customs Duties & Section 301 Tariffs (exact per-SKU HS code rate, never averaged)**:
   ```text
   SKU_Duty = SKU_Total_FOB_Home_Currency * (Base_HTS_Rate + Additional_Tariff_Rate)
   ```
4. **Customs Brokerage, Merchandise Processing Fee (MPF), & Harbor Maintenance Fee (HMF) (split by FOB value)**:
   ```text
   SKU_Brokerage_Share = Total_Brokerage_Fees * (SKU_Total_FOB / Shipment_Total_FOB)
   ```
5. **Final Unit Landed Cost**:
   ```text
   Unit_Landed_Cost = (SKU_Total_FOB + SKU_Duty + SKU_Freight_Share + SKU_Brokerage_Share) / Quantity_Received
   ```

## Included CSV Templates

- [`templates/mixed-container-landed-cost-allocation.csv`](templates/mixed-container-landed-cost-allocation.csv): 4-SKU mixed LCL ocean shipment worked example combining CBM ocean allocation, FOB brokerage split, and per-SKU HS duty rates.
- [`templates/shopify-cogs-unit-cost-import.csv`](templates/shopify-cogs-unit-cost-import.csv): Clean SKU unit-cost update log for updating Shopify `Cost per item` after container arrival.

## Free Browser Calculators (No Login)

If you want to run quick container scenarios without setting up spreadsheet formulas:

- [Multi-SKU Import Landed Cost Calculator](https://landedpo.com/tools/landed-cost-calculator) (supports mixed CBM, kg, FOB, and per-SKU HS duty splits with CSV export and clean PDF print)
- [43-Second Calculator Demo Video (YouTube)](https://www.youtube.com/watch?v=oxtXhYz-MaY) (mixed ocean CBM, air kg, HS duty surcharge, and Shopify COGS CSV export walkthrough)
- [CBM Ocean Freight Allocation Calculator](https://landedpo.com/tools/cbm-ocean-freight-allocation-calculator)
- [Import Tariff & Gross Margin Simulator](https://landedpo.com/tools/import-tariff-margin-calculator)

## Shopify Stocky Migration & 1-Click Cost per Item Sync

If you sell on Shopify, are migrating off Stocky, and prefer not to upload CSV files after every shipment:

- [TrueCost PO on Shopify App Store](https://apps.shopify.com/truecost-po): Embedded Shopify app (Free Starter $0/mo for 1 store-currency PO sync/mo up to 15 SKUs, or $19/mo flat Unlimited with 7-day free trial) with 1-click Stocky CSV import, mixed freight and tariff allocation (by CBM, weight, FOB value, or quantity), 1-click writeback of latest or weighted-average landed cost to Variant `Cost per item`, and 1-click undo.
- [Shopify Stocky Landed Cost Alternative Comparison](https://landedpo.com/compare/shopify-stocky-alternative): Side-by-side breakdown of Shopify Native Admin POs ($0), TrueCost PO (Free / $19/mo), multi-channel LandedPO Web ($49/mo), Stockie, EasyScan, and Cin7 Core.

## License

MIT
