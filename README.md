# 📦 IT Asset Management System

A browser-based IT asset tracking system for managing hardware inventory across an organization. Track laptops, desktops, servers, printers, networking equipment, and more.

## Features

- ➕ **Add, edit, and delete** assets with full details
- 🔍 **Search** assets by name, tag, serial number, user, or location
- 🗂️ **Filter** by asset type and status
- 📊 **Dashboard stats**: Total, Active, In Maintenance, Retired counts
- 🏷️ **Status tracking**: Active, Maintenance, Retired, Missing
- Pre-loaded with 8 sample assets to demonstrate functionality

## Asset Fields

| Field | Description |
|-------|-------------|
| Asset Tag | Unique identifier (e.g. ASSET-0042) |
| Name | Device model/name |
| Type | Laptop, Desktop, Server, Printer, Switch, Router, Monitor, Other |
| Assigned To | Employee name or department |
| Location | Physical location in the building |
| Status | Active / Maintenance / Retired / Missing |
| Purchase Date | Date the asset was acquired |
| Serial Number | Manufacturer serial number |

## How to Use

1. Clone the repository
2. Open `index.html` in any browser — no installation needed
3. Use **+ Add Asset** to log new hardware
4. Click **Edit** on any row to update asset details
5. Use the search bar and filters to quickly locate assets

## Technologies

- HTML5, CSS3, Vanilla JavaScript
- No backend, no database, no build tools
- All data is managed in-memory (can be extended with localStorage or a backend)

## Potential Extensions

- Export to CSV/Excel
- Barcode/QR code generation per asset tag
- Warranty expiry alerts
- REST API backend integration (Node.js/Python)
- Multi-user support with login

---
*Part of my IT portfolio — also see: [PC Troubleshooting Knowledge Base](#) and [Network Scanner Tool](#)*
