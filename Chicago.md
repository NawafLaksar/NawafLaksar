[← Nawaf Bin Laksar](https://github.com/NawafLaksar) &nbsp; / &nbsp; Team project &nbsp; / &nbsp; Laravel 12

# Chicago Chicken City
### Food and beverage inventory management

A manager needs to know what the restaurant has ordered, what has actually arrived and what went to waste. Our team built a shared system where suppliers respond to orders, staff record stock changes and managers review the results.

[Team source code](https://github.com/Cb24137/Chicago-Chicken-inventory-) · [Railway deployment · staff access only](https://chicago-chicken-inventory-production.up.railway.app/login)

![The dashboard compares the selected date range with the previous period.](Chicago-Overview.jpg)

## 01 &nbsp; Order from a supplier

Staff select one supplier and add items to the order. The system reads unit prices from inventory and calculates each subtotal. The supplier can then approve or reject the order.

![Create Purchase Order with a supplier selector, inventory line items and an automatic grand total](Chicago-Orders.jpg)

**Why the order status matters**  
An open order represents a commitment. The spending report counts an order once staff confirm receipt, so a pending delivery does not inflate spending.

## 02 &nbsp; Account for waste

A damaged package and an expired ingredient call for different follow-up. Staff record a reason alongside the quantity and unit. The separate record date determines when the loss appears on the dashboard.

![Waste entry form showing the reason, unit, expiry date and record date](Chicago-Waste.jpg)

## 03 &nbsp; Review and share reports

Managers can filter inventory by category and stock status, then export a CSV for analysis or print a PDF for a meeting. The same workspace covers purchasing, suppliers, storage, waste and the operational summary.

![Report tabs, category and stock filters, CSV and PDF export and print controls](Chicago-Reports.jpg)

## How the records fit together

The order holds the supplier relationship. Each line connects that order to an inventory item. Storage assignments link items to physical locations, while waste records can reference an inventory item directly.

```mermaid
flowchart TD
    S[Supplier] -->|receives| P[Purchase order]
    P -->|contains| L[Order line]
    L -->|references| I[Inventory item]
    W[Waste record] -->|can reference| I
    I --> A[Storage assignment]
    A --> T[Storage location]
```

*These screenshots show the deployed interface with staff identities, financial totals and live records excluded.*
