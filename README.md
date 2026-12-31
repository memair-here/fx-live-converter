FX Live Converter — Excel Add-in

A lightweight, real-time multi-currency converter sidebar (Task Pane Add-in) for Microsoft Excel (Desktop & Web), built with HTML, Tailwind CSS, and Office.js.

Live Demo: https://memair-here.github.io/fx-live-converter/

Features

Multi-Currency Support (26+ Global Currencies): Supports major and regional currencies including SGD, USD, PKR, SAR, AED, EUR, GBP, QAR, KWD, OMR, BHD, MYR, THB, INR, BDT, LKR, CAD, AUD, NZD, CHF, JPY, CNY, HKD, KRW, TRY, and EGP.

Live Exchange Rates: Fetches real-time rates automatically from exchangerate-api.com with open.er-api.com as a backup and cached offline fallback.

Custom / Manual Rate Override: Optional checkbox to enter a custom agreed rate (e.g., bank or vendor rate like 1 ﷼ = 73.99 Rs). Dropdown options update dynamically with actual currency symbols.

Clean, Compact UI: Dropdown selectors display only the flag and currency code (no text cutoff in narrow Excel sidebars), with the full currency name shown clearly underneath.

One-Click Excel Integration:

Insert to Active Cell: Inserts the exact conversion formula (=amount*rate) directly into the selected Excel cell.

Insert Table: Drops a clean live conversion table comparing the base currency against popular currencies.

Copy Formula: Copies the Excel formula to your clipboard.

Interactive Simulator: Includes a built-in Sheet1 preview grid when opened outside Excel.

Popular Rates & History: Quick-select table for major currencies and a recent conversions log.

Dark & Light Mode: Toggle between clean light and dark themes.

How to Install in Excel

Option 1: Excel for the Web (Easiest)

Download or create manifest.xml pointing to https://memair-here.github.io/fx-live-converter/.

Open Excel for the Web and open any workbook.

Go to Home / Insert → Add-ins → More Add-ins → MY ADD-INS.

Click Upload My Add-in and select manifest.xml.

Option 2: Excel Desktop (Windows)

Save manifest.xml inside a local folder (e.g., C:\ExcelAddins) and share that folder via Properties → Sharing.

In Excel, go to File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs.

Add the shared folder network path (e.g., \\YOUR-PC\ExcelAddins), check Show in Menu, and click OK.

Restart Excel, then go to Insert → My Add-ins → Shared Folder → FX Live Converter.

How to Use

Enter the Amount and select From and To currencies.

(Optional) Check Use Custom Rate if you want to override the live API rate with your own agreed rate.

Click any cell in Excel and press Insert to Active Cell (or Insert Table / Copy Formula).

Tech Stack

HTML5 & Vanilla JavaScript

Tailwind CSS

Office.js

GitHub Pages (Hosting)
