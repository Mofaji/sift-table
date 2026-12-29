# Sift Table

A Power BI custom visual: a table with a filter under every column header.

Pick values in a header, or click a row, and Sift Table sends a real report filter to Power BI, the way a slicer does. Other visuals on the page follow it, and bookmarks capture it.

**Current version: 1.4.3** · [Download SiftTable.pbiviz](SiftTable.pbiviz) · [Releases](https://github.com/Mofaji/sift-table/releases)

![Sift Table with the Region filter open under its header](images/header-filters.png)

## Contents

- [What is new in 1.4.3](#what-is-new-in-143)
- [What is new in 1.4.2](#what-is-new-in-142)
- [What is new in 1.4.1](#what-is-new-in-141)
- [What is new in 1.4.0](#what-is-new-in-140)
- [What is new in 1.3.0](#what-is-new-in-130)
- [What is new in 1.2.1](#what-is-new-in-121)
- [What is new in 1.2.0](#what-is-new-in-120)
- [What is new in 1.1.0](#what-is-new-in-110)
- [What is in this repository](#what-is-in-this-repository)
- [Use it in your report](#use-it-in-your-report)
- [Try the demo report](#try-the-demo-report)
- [Features](#features)
- [Format pane](#format-pane)
- [Security](#security)
- [Good to know](#good-to-know)
- [Tested](#tested)

## What is new in 1.4.3

- **Fixed: a measure that returns text such as `2026-01` no longer shows as 2,026** ([#3](https://github.com/Mofaji/sift-table/issues/3)). Power BI can label a measure as a number when one branch returns text and another returns a number. Sift Table now checks the values too: if a measure contains text that is not a number, the column shows as text, with a value list filter instead of a range. Measures that return only numbers stay numbers.

Import the new file over the old visual. Your settings stay.

## What is new in 1.4.2

- **Select rows without filtering the report** ([#2](https://github.com/Mofaji/sift-table/issues/2)). With **Interactions > Row click filters the report** off, a click used to do nothing, so Copy rows always copied every row. Now a click selects the row inside the table. Ctrl+click adds rows, and the selected rows show the highlight, a dashed **Selected** chip, **Clear all** and the status bar count. **Copy rows**, **Export CSV**, **Export to Excel** and Ctrl+C take only those rows. Nothing goes to the report, so the other visuals do not reload.
- New switch: **Interactions > Row click selects rows when it does not filter**, on by default. Switch it off to get the 1.4.1 behaviour back, where a click does nothing.
- If you switch **Row click filters the report** off while rows are selected, the rows stay selected in the table and their filter leaves the report.

![Row click filters the report is off: two rows selected, a dashed "Selected 2 rows" chip, "1 on this table only" in the status bar, and the Total Revenue card unchanged at $286K](images/v142-local-select.png)

Import the new file over the old visual. Your settings stay.

## What is new in 1.4.1

- **Fixed: selecting a row no longer scrolls the table back to the top** ([#1](https://github.com/Mofaji/sift-table/issues/1)). In virtual scroll, every update from Power BI (a row click causes one) reset the scroll position. The table now stays where it was, so the row you clicked stays in view. Clearing the selection keeps the position too.

Import the new file over the old visual. Your settings stay.

## What is new in 1.4.0

New options for filters, totals and cells. Nothing changes in an existing table until you switch an option on.

![A Sift Table with a blue header from Style JSON, North rows tinted across the whole row, blank couriers shown as "not shipped", units with a " pcs" suffix, negatives red in brackets, a two-line note column, and a ratio total of 44% that matches the Gross Margin % card](images/v140-format.png)

### Filters

- **Text conditions.** In a text column's filter, choose **Contains**, **Starts with** or **Does not contain**, type the text and press Enter. Like a ticked value, the condition filters the report.
- **Rolling dates.** In a date column's filter, set **Last 6 months** (or days, weeks or years) and select **Apply**. The filter ends today and moves with the date, so a saved report always shows the last 6 months. Bookmarks keep it.
- **Top / bottom N.** In a number column's filter, choose **Top** or **Bottom**, type N and select **Apply**. The Nth value becomes the edge of an ordinary range filter, so ties are included.
- **Filter icon after the header text.** **Filters and search > Filter position > Icon after the text** puts the filter icon right after each column name.

![Region filter with "Contains th" typed, Order Date on "last 6 months"; the Order Count card follows both](images/v140-text.png)

![The Order Date filter with the rolling row "Last 6 months" lit, up to today](images/v140-rolling.png)

### Totals and grouping

- **Ratio total.** **Specific column > Total > Ratio of two columns**, then pick the top and bottom fields in the two pickers that appear, for example Gross Profit over Revenue. The total is sum(top) / sum(bottom) over the rows it covers: the rate of the total, the way a DIVIDE measure totals, not an average of the row rates. Groups get the same ratio. The two fields can sit in **Hidden fields**.
- **Totals row at the top.** **Totals and grouping > Totals row at the top** keeps the totals right under the headers.
- **Expand all / Collapse all groups.** Both are in the header menu (…) while rows are grouped.

### Cells

- **Blank cells.** **Specific column > Blank cells show**: a dash (default), nothing, *(Blank)*, or your own text such as "not shipped".
- **Negative numbers.** **Specific column > Negative numbers**: -1,234, red, (1,234) or red (1,234). The totals row follows.
- **Prefix and suffix.** Text before or after a number, such as `~` or ` pcs`. Copy rows and the exports keep the plain number.
- **Date format.** Per date column: the model's format, 03 Jan 2025, 2025-01-03, 03/01/2025, 01/03/2025 or Jan 2025.
- **Max lines.** With **Wrap values** on, stop a long text after N lines. The full text is in the cell's tooltip.
- **Header tooltip.** **Specific column > Header tooltip** explains a column when you hover over its name. The name gets a dotted underline.
- **Colour the whole row.** On a background rule, **Colour the whole row** paints the entire row when the rule matches. Rules and colours set on other columns still win, and red negatives stay red.

### Style and keyboard

- **Style JSON overrides Format pane.** By default the Format pane wins over Style JSON. Switch on **Style > Style JSON overrides Format pane** to make the JSON win, columns included. Useful when one JSON should restyle a table whose pane settings you do not want to reset one by one.
- **Keyboard.** Click into the table, then use the arrow keys, Page Up / Page Down, Home and End to move a row focus. **Ctrl+C** copies the selected rows, or the focused row when none is selected.

### Before you upgrade

- Import the new file over the old visual. Your settings stay, and every new option starts off.
- Why Ratio and not the measure's own total: Power BI gives custom table visuals no engine totals, so Sift Table cannot ask the model for a measure's total. Ratio works out the same rate of the total from two fields in the table.

## What is new in 1.3.0

Seven requests from one reader's list, all in this release.

![Left: a dark table styled from Style JSON, with filter icons in the headers and Region = North on. Right: a cream table with the filters above the headers, links from hidden fields and no status bar, following the North filter](images/v130.png)

- **Save a table's style as text.** Open the `{ }` panel in edit mode and select **Copy style**. You get every setting of that table as JSON, columns included. Paste it into **Style > Style JSON** on another Sift Table, or save it as a `.json` file and edit it in VS Code. Settings in the Format pane win over the JSON, so you can still adjust one table.
- **Hide the "…" in the headers.** **Column headers > Options button (…)**: Always, On hover, or Off (right-click). With Off, right-click a header (or press Shift+F10) to open its menu.
- **Choose where the filters sit.** **Filters and search > Filter position**: below the headers, above the headers, or as an icon in the top right corner of each header. The icon lights up when that column has a filter.
- **Copy rows has no 20,000 row limit.** It copies every row loaded into the table. Select **Load more** first, or switch on **Interactions > Load all rows automatically**, to copy past 30,000.
- **Hide the status bar.** **Totals and grouping > Status bar** hides the row count line under the table. The totals row was already a switch: **Totals and grouping > Show**.
- **Table background.** **Values > Background**. Bands, lines, hover, selection, menus and popovers follow it. On a dark background the text turns white unless you set a text colour.
- **Links without a link column.** A new **Hidden fields** well takes fields that a column uses but that are not shown: URLs, colours and icons. They are not columns and are not in the Columns menu. Or skip the field: **Specific column > Links > Link template** builds the address from the cell, such as `https://www.bing.com/search?q={value}`. `{value}` is the cell; `{Region}` is any field by name.

![The { } panel in edit mode: the filter Power BI receives, then the table's style as JSON with Copy style](images/style-json.png)

### Style JSON

```json
{
  "header":  { "color": "#FFFFFF", "background": "#1F4E9A", "menuButton": "off" },
  "values":  { "background": "#101820", "color": "#E8EEF5", "fontSize": 10 },
  "filters": { "filterPosition": "corner" },
  "columns": { "Revenue": { "dataBar": true, "format": "whole" } }
}
```

- The keys are the Format pane's cards and settings. `columns` is keyed by the column name.
- Colours are hex codes. Anything the visual does not know is ignored. If the JSON cannot be read, a message says why and the table keeps its Format pane settings.
- Order of precedence: the Format pane, then the report theme, then Style JSON, then the preset.
- **For every Sift Table in the report at once**, put the settings in the report theme under `visualStyles` with the visual's id `siftTable37558C6455D74B6D80A77ABDBC28F82C`. A theme counts like the Format pane, so it wins over Style JSON.

### Before you upgrade

- Import the new file over the old visual. Your settings stay.
- Helper fields you bound in **Columns** and hid still work. To tidy up, move them to **Hidden fields** and pick them again in **Specific column**.
- A column in **Hidden fields** still splits rows, like any field in a table. Use a measure there, or a column with one value per row.

## What is new in 1.2.1

- **Active filter background.** A filter cell with a filter on keeps the header text colour, but its fill came from the preset, so white header text on a pale fill could not be read. Set the fill in **Column headers > Active filter background**.
- **Specific column is grouped.** After you pick a column in *Apply settings to*, its settings sit in collapsible groups: **Filter, total and layout**, **Number format and data bar** (number columns), **Icons**, **Colours** and **Links**.

Import the new file over the old visual. Your settings stay.

## What is new in 1.2.0

![Icons from rules, from a field and from an SVG measure, with a coloured header](images/icons.png)

### Fixed

- **The filter row follows the header colours.** The filter boxes under the headers took the values text colour, so a coloured or dark header got a filter row that did not match. They now use **Column headers > Text colour** and **Background**.
- **Arrow and traffic-light icons sit on the same line as the value.** They were drawn on a line of their own above it.

### New

- **Custom icons in the rows**, on any column, set in **Specific column > Icons**:
  - **From a field.** A measure returns the icon: an SVG image (`data:image/svg+xml;utf8,<svg ...>`, the same as SVG KPI measures), a shape name with an optional colour such as `check`, `warn #C98A0B` or `circle #D2453F`, or an emoji or symbol such as `✅` or `▲`.
  - **Rules.** Up to three rules, each with a condition, one of 14 shapes and a colour. A rule can look at this column or another one, such as a star on Courier when Revenue is 900 or more.
  - **Icon position:** left of the value, right of the value, or icon only, like the native table. With icon only, the value shows as a tooltip.
- The Excel button's tooltip now says what it does: **Export to Excel with the current layout**.

### About "Data with current layout"

In Power BI's own **Export data** dialog, *Data with current layout* is greyed out for every custom visual. Power BI offers it only for its native table and matrix, and a custom visual cannot switch it on. Use the **Excel** button in the Sift Table toolbar instead: it exports the visible columns in their order, with the sort, the filters, the number formats and the column widths.

### Before you upgrade

- Import the new file over the old visual. Your settings stay.
- If you set a header text colour, the filter row now takes it too.

## What is new in 1.1.0

### Fixed

- **Clicking a row now filters the other visuals.** In 1.0.x the row turned green and nothing else changed. Power BI treats any visual that can send report filters as a slicer, and ignores row selections from it without an error. Row clicks now go out as report filters, the same way the header filters do.
- **Date filters no longer slip by a day.** In time zones east of UTC, a date filter could move back one day after Power BI confirmed it.
- **Date Hierarchy fields no longer break the other filters.** A level such as Year or Month cannot filter the report from a custom visual, so it now stays in the table.
- **A row selection stays on the right row** after a refresh. It follows the row's values, not its position.
- **A filter left behind by a removed column** is cleared.

### New

- **Each reader keeps their own layout.** In reading view, column widths, order, hidden columns, sort, grouping and frozen columns are remembered for that reader. **Reset my layout** goes back to the author's.
- **Excel export** next to CSV, with real numbers and dates.
- **Wrap values** on text columns. Each row grows to fit its text.
- **Conditional rules** for background and text colour, by value or from another field.
- **Right-click a row** for Power BI's menu with that row as context, including drillthrough.

### Before you upgrade

- A row click now filters the report, which existing reports did not do. Switch it off in **Format > Interactions > Row click filters the report**.
- Import the new file over the old visual. Your settings stay.
- Coming from the community fork (1.0.0.9 to 1.0.0.14)? Word wrap and conditional rule settings use the same names, so they should carry over. Try it on a copy of the report first.

## What is in this repository

| File | What it is |
| --- | --- |
| `SiftTable.pbiviz` | The visual. Import this into your own report |
| `SiftTable.pbip` | The demo report. Open this in Power BI Desktop |
| `SiftTable.Report/` | The demo report pages, with the visual already inside |
| `SiftTable.SemanticModel/` | The demo model: 1,200 fake orders, stored in the model |
| `images/` | The screenshots on this page |

## Use it in your report

1. Download [`SiftTable.pbiviz`](SiftTable.pbiviz).
2. In Power BI Desktop, open the Visualizations pane, select **...** > **Import a visual from a file**, and pick the file.
3. Add Sift Table to a page and drag columns and measures into **Columns**, left to right. Fields that only feed a link, a colour or an icon go in **Hidden fields**.
4. Shape it in the Format pane: **Style**, **Filters and search**, **Column layout**, **Totals and grouping**, **Interactions** and **Specific column**.

## Try the demo report

1. Download or clone this repository.
2. Open `SiftTable.pbip` in a recent version of Power BI Desktop. The visual is already inside the report.
3. Select **Refresh** once. The data is stored in the model, so there is no data source to connect.

The demo is one page, **Live demo**, with the table on the whole canvas. Product opens a product page and Status is coloured by a measure, both from **Hidden fields**. Delivery Days shows traffic lights. To see row clicks at work, add a card or a chart to the page and click a row.

## Features

### Row click

![Two selected rows in Sift Table filter a native table, a chart and two cards](images/row-click.png)

- **Click a row** to filter every other visual by it. **Ctrl+click** adds rows. Click the row again, or the x on the **Selected** chip, to clear.
- The filter uses every model column in the table, so it means that exact row. When hidden columns are combined away, it uses the columns you see.
- Bookmarks and the saved report bring the selection back.
- With **Row click filters the report** off, a click selects the row in the table only (dashed chip). Copy rows and both exports take the selected rows. Switch off **Row click selects rows when it does not filter** too to make clicks do nothing.
- A second Sift Table on the page follows it too, and so do visuals such as Power Apps that take their rows from Power BI.

### Filters

| Column type | Filter under the header |
| --- | --- |
| Text | Searchable value list with counts, Select shown, Invert and (Blank). Values with no rows left under the other filters drop out of the list, like Excel; one click brings them back. **Contains, Starts with or Does not contain** a text |
| Number | Min / max, drag across a histogram, Above average, Top 10%, Bottom 10%, **Top / bottom N**, or a value list |
| Date | From / to, presets anchored on the latest date in the data (Last 7 / 30 days, This month, This quarter, YTD, Last year), a month strip you can drag across, and a **rolling** last N days, weeks, months or years up to today |

- A filter on a model column becomes a report filter. A filter on a measure, and the search box, narrow this table only.
- Choose per column in **Specific column > Filter**: Report, This table only, or Off.
- One chip per active filter. A solid dot means it filters the report; a dashed ring means this table only.
- Bookmarks, Reset to default and the saved report bring the report filters back.
- The `{ }` panel shows the exact filter JSON Power BI receives.

### Table

- Sort, resize (double-click to fit), move, freeze and hide columns.
- **Each reader keeps their own layout** in reading view. An author's changes in edit mode are saved in the report and are everyone's starting point.
- Hiding a column combines rows on the visible ones, the way the native table regroups when a field is removed. The totals row stays exact. A measure re-totalled outside the model is marked `≈`. Switch it off in **Column layout**.
- Group rows with subtotals; expand or collapse all groups from the header menu. Totals row at the bottom or the top, with Sum, Average, Min, Max, Count, Count distinct, **Ratio of two columns** or None per column.
- Keyboard: arrow keys, Page Up / Page Down, Home and End move a row focus; Ctrl+C copies.
- Virtual scrolling or pages. 30,000 rows per load, with Load more or loading everything automatically. Search, sort order and value lists are worked out once per data load, so large tables stay responsive.

### Cells

- The model's format strings, or a per-column override.
- Data bars, conditional colour (higher or lower is better), and icons: arrows, traffic lights, or up / down by sign.
- **Custom icons** on any column: from a field (an SVG measure, a shape name with a colour, or an emoji) or from up to three rules. Left of the value, right of it, or icon only.
- **Conditional rules** for background and text: equals, greater than, contains, starts with, is blank and more. Two rules each; the first match wins. A rule can look at this column or another one. Values read as `1000`, `75%`, `2026-03-01` or text.
- **Colour from a field**: a measure returns a hex code such as `#0F8F4F`, shown as text colour, background or a pill. This works like fx **Field value**, on text columns too.
- **Link from a field**: show one value and open another. A cell shows "@user" and opens the profile URL from a field in **Hidden fields**.
- **Link template**: build the address from the cell and other fields, such as `https://example.com/orders/{value}?region={Region}`. Values are URL-encoded.
- **Wrap values**: long text runs over several lines and the row grows to fit, up to a maximum number of lines if you set one.
- **Blank cells** as a dash, nothing, *(Blank)* or your own text. **Negative numbers** in red and / or brackets. **Prefix and suffix** on numbers. A **date format** per column. **Header tooltips**.
- A background rule can **colour the whole row**.

### Style and output

- Presets Mint, Slate, Paper, Night and High contrast. Follows Windows high-contrast mode.
- **Table background**, with readable colours worked out from it.
- **Style JSON**: a table's look as text you can copy, paste and edit.
- **Interface size**: the toolbar, filters and menus follow the values text size, or a fixed 100–250%, so they stay readable on 4K canvases.
- Export to **Excel** or CSV, and Copy rows. Each takes the selected rows, or every loaded row the filters leave.

## Format pane

| Card | What you set |
| --- | --- |
| Style | Preset, accent, density, **Style JSON**, **Style JSON overrides Format pane**, interface size |
| Column headers, Values, Gridlines and border | Text sizes, colours, **options button (always, on hover, off)**, active filter background, **table background**, alternating rows, lines |
| Column layout | Frozen columns, fit and stretch, scroll or pages, combining rows, **Remember each reader's layout**, **Reader layout name** |
| Filters and search | Column filters and their **position (below, above, icon in the header corner, icon after the text)**, sending filters to the report, search box, chips, counts, number filter type |
| Totals and grouping | Totals row and label, group by, start collapsed, **totals row at the top**, **status bar** |
| Interactions | **Row click filters the report**, **Row click selects rows when it does not filter**, **Export Excel button**, Export CSV, Copy rows, the `{ }` panel, load all rows |
| Specific column | Per column, in collapsible groups: filter, total, alignment, number format, data bar, conditional colour, **icons (sets, from a field, or rules; left, right or icon only)**, **background and text rules**, colour and link from a field, **link template**, wrap values and **max lines**, width, **ratio total**, **blank cells**, **negative numbers**, **prefix / suffix**, **date format**, **header tooltip**, **colour the whole row** |

## Security

- **No network access.** The visual makes no requests of its own and does not ask for the WebAccess privilege. Nothing loads from outside the report.
- **Two optional privileges.** `ExportContent` is for Excel and CSV export. `LocalStorage` is for each reader's layout. If your Power BI admin switches either off, the rest of the visual still works.
- **What is stored for a reader:** column names, widths, order, hidden columns, sort, grouping and frozen columns. No data values and no filters.
- **No HTML injection.** The visual builds its DOM with `createElement` and `textContent` only: no `innerHTML`, `eval` or dynamic code.
- **Links** open only `http://` and `https://` addresses, through Power BI's own `launchUrl`. A link template URL-encodes every value it fills in, so a value cannot change the address outside its slot. **Colours** from a field must be hex codes; anything else is ignored. **Icons** from a field are drawn only from image data inside the value (`data:image/...`), a built-in shape name or a short symbol. Image addresses on the web are not loaded.
- **Exports are safe to open in Excel.** In CSV and copied rows, text that starts like a formula (`=`, `+`, `-`, `@`) gets a leading `'`. In the Excel file it is stored as text, which Excel does not evaluate.

## Good to know

- Only model columns can filter the report. A filter on a measure narrows the table only, and so does a row click in a table that has only measures.
- Other visuals are **filtered**, not dimmed. Power BI offers no highlight from a visual that acts as a slicer.
- A row selection saved with the report stays applied, like a slicer selection. Clear it before you publish.
- Changing a header filter, or hiding or showing a column, clears the row selection.
- A table with a single Yes/No column restores a bookmarked row selection as a header filter. The report is filtered the same way.
- **Reader layout** needs a signed-in reader and the tenant setting for custom visual local storage. It lives in that browser, Power BI removes it 29 days after the last change, and it does not apply to PDF or PowerPoint export. Without it, a reader's changes last for the visit. Two tables with the same columns share a layout unless you give them different names in **Reader layout name**.
- Cells follow the model's format, so a `$#,0` column shows each row rounded. The totals row, Copy rows and both exports use the exact values, so a SUM in Excel matches the totals row.
- Exports and Copy rows cover the rows loaded into the table. Exports stop at Power BI's 30 MB limit.
- Style JSON is stored in the report like any other setting. Format pane settings and the report theme win over it, unless **Style JSON overrides Format pane** is on.
- A **rolling** date filter counts back from today. The date presets (Last 7 days and so on) count back from the latest date in the data.
- **Top / bottom N** sends a range filter from the Nth value, so equal values at the edge are all kept and other visuals get the same rows.
- A **text condition** is a report filter on that column, like ticked values. It matches without regard to case.
- Power BI's own *Export data > Data with current layout* is not available for custom visuals. The Excel button in the toolbar is the current-layout export.
- For rates and percentages, set **Total** to **Ratio of two columns** (for example Gross Profit over Revenue) or None. A row average is not the rate of the total.
- A date column needs the Date or Date/Time data type to get the date filter. With auto date/time on, pick the plain field, not **Date Hierarchy**.
- The Power Apps visual takes at most 1,000 records from Power BI.
- Some organisations block custom visuals that do not come from AppSource. That is an admin setting in the Power BI tenant.

## Tested

- **In Power BI Desktop 2.160, with real clicks:** row click on text, number, date and blank values, Ctrl+click and clearing, a native table, card, chart and second Sift Table following it, header filters together with row clicks, combined rows, bookmarks, save and reopen, word wrap and rules.
- **1.4.3 in Power BI Desktop:** a measure returning `yyyy-MM` text in one branch and a number in another showed 2,025 with a range filter in 1.4.2, and shows 2025-01 with a value list in 1.4.3. In a test host: measures that return only numbers keep their number format and range filter.
- **1.4.2 in Power BI Desktop, with real clicks, checked against a card on the same page:** with Row click filters the report off, a click and a Ctrl+click selected two rows; the Total Revenue card did not change; the chip was dashed and the status bar said *1 on this table only*; Copy rows put those 2 rows on the Windows clipboard; Clear all brought back all 1,200 rows. In a test host: switching the option off while rows were selected took their filter out of the report; with both options off, or in a read-only host, a click did nothing.
- **1.4.1 in Power BI Desktop 2.160, with real clicks:** on the Live demo page, scrolled about 9,000 px down, selecting and then clearing a row kept the scroll position.
- **1.4.0 in Power BI Desktop 2.160, with real clicks, checked against cards on the same page:** Region contains / does not contain a text (543 + 657 = 1,200 orders); Order Date last 12 months; Revenue top 25 and bottom 10; the filter icon after the header text; a ratio total that matches a DIVIDE measure card, also after a filter; Style JSON overriding the pane, per column too; blank text, red bracketed negatives, suffix, date format, two-line notes, header tooltip, whole-row colour; collapse and expand all groups; arrow keys and Ctrl+C to the Windows clipboard.
- **1.3.0 in Power BI Desktop 2.160, with real clicks:** Style JSON on a dark table and Copy style to the Windows clipboard; options button off, on hover and right-click; filters above the headers and as header icons, with a header icon filtering a second table; status bar off; a cream table background; links from a hidden field and from a template; Copy rows with 50,000 rows; a report theme styling every Sift Table; the demo report with its helpers in Hidden fields.
- **1.2.1 in Power BI Desktop 2.160:** white header text on a dark header with a dark active filter fill; the Specific column groups open and close and show each column's settings.
- **1.2.0 in Power BI Desktop 2.160:** filter row colours with a custom header and with the Night preset; icons from rules, from a shape name, from an emoji and from an SVG measure; left, right and icon only; the Format pane options for text and number columns.
- **Outside Power BI:** the Excel file opened in Excel; reader layout against a simulated host.
- **Not yet tested in the Power BI service:** reader layout, export, drillthrough and Power Apps. Please [open an issue](https://github.com/Mofaji/sift-table/issues) if something is off.

## Credits

Built by [faizaan.me](https://faizaan.me) · contact@faizaan.me

Word wrap, conditional rules and Excel export were first added in a community fork, [MrMout06/sift-table](https://github.com/MrMout06/sift-table). They are rebuilt here.

Released under the [MIT License](LICENSE). Includes powerbi-models, powerbi-visuals-api and powerbi-visuals-utils-formattingmodel, © Microsoft Corporation, MIT License.
