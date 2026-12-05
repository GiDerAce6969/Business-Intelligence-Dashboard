# Sales Analytics Dashboard

An interactive sales dashboard that runs in the browser. Upload a sales file and get revenue trends, top employees, top customers, top parts, seasonality, a 6-month forecast and an automatic written report. Upload a second file to compare two datasets side by side.

The whole dashboard is one `index.html` file (HTML, Tailwind CSS, JavaScript and Chart.js). There is no server and no build step, and your data is processed in your own browser.



---



![Dashboard overview](Dashboard.png)



---

## Why this project exists

This is a practice project for the full analytics workflow: loading messy exports, cleaning them, exploring the data, and presenting the answers in a form a manager can use without opening a notebook.

The dashboard answers questions such as:

- Which sales employee contributes the most?
- Which part numbers sell the most, by revenue and by units?
- Which month or quarter is the strongest?
- Which customers contribute the most, in MYR and in USD?
- Where is revenue heading over the next few months?
- How does one dataset (a year, a region, a team) compare with another?

---

## Features

| Area | What you get |
|---|---|
| **Upload** | CSV, TSV, XLSX, Parquet, Markdown tables and JSON, by drag and drop |
| **Column detection** | Columns are matched automatically, with a manual mapping panel if needed |
| **Filters** | Year, order status (Open or Closed), sales employee, and MYR or USD |
| **KPIs** | Revenue, growth versus the prior year, order lines, active customers, top employee |
| **Charts** | Monthly revenue by year, seasonality index, top 10 employees, top 10 customers, customer concentration (Pareto), forecast with an 80% range |
| **Parts table** | Top 10 parts by revenue or by units |
| **Written report** | A summary generated from the current filters, with Copy report and Export PDF |
| **Compare** | Two datasets side by side: metrics table, overlay charts, biggest customer gains and declines |
| **Clear all** | Resets everything so you can start with another dataset |

---

## Quick start

### Option 1: GitHub Pages (recommended)

1. Put `index.html` (and optionally `data.json`) in your repository.
2. Go to **Settings, Pages**, choose **Deploy from a branch**, then your main branch and the root folder.
3. Open the link GitHub gives you.

### Option 2: Run it on your computer

Browsers block a page from reading local files when you double-click it, so start a small local server:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

You can also open `index.html` directly and use the upload box. Only the automatic loading of `data.json` needs the server.

> Until you upload a file or add a `data.json`, the page shows **synthetic demo data**. A yellow banner tells you when this is the case.

---

## How to use it

1. **Load data.** Drop a file into the upload box. The page reports how many rows it read and which columns it used.
2. **Check the mapping.** If a required column is not found, a panel lets you choose it. **Adjust column mapping** reopens it at any time.
3. **Filter.** Choose a year, an order status, an employee, and MYR or USD. Clicking an employee bar filters the whole page to that person.
4. **Read the report.** The Analytical report at the bottom updates with your filters. Use **Copy report** or **Export PDF** to share it.
5. **Compare.** Use **Compare with a second dataset** to load file B. The comparison section appears at the bottom of the page. **Remove comparison** drops B.
6. **Start over.** **Clear all** removes everything and shows an empty page.

### Columns the dashboard understands

| Field | Required | Examples of accepted names |
|---|---|---|
| Date | Yes | `doc_date`, `date`, `order date`, `month` |
| Sales employee | Yes | `employee`, `sales employee`, `salesperson` |
| Customer | Yes | `customer_name`, `customer`, `customer_code` |
| Revenue (MYR) | Yes | `amount_myr`, `revenue`, `amount`, `line total` |
| Revenue (USD) | No | `amount_usd`, `usd` |
| Status | No | `is_open`, `doc_status`, `status` |
| Part number | No | `part_number`, `sku`, `item` |
| Description | No | `item_desc`, `description` |
| Quantity | No | `qty`, `quantity` |
| Unit of measure | No | `uom`, `unit` |
| Line type | No | `line_type` (rows marked `replacement` are left out of the parts table) |

Notes:

- The first row of each file or sheet must be the column titles.
- Dates such as `2026-01-09`, `09.01.2026`, `2026-01` and Excel dates are understood. A date like `03/04/2026` is read as day first.
- If there is no USD column, the USD view uses a fixed rate that you can set in the mapping panel (default 1 USD = 4.30 MYR).
- If there is no status column, every row counts as Closed.
- A `data.json` created by the export notebook loads directly and is the fastest option for large datasets.

### Large files

| Format | Behaviour |
|---|---|
| CSV | Read in chunks, so very large files (hundreds of MB) are fine |
| XLSX, Parquet | Loaded fully into memory, so very large files can be slow or fail |
| Parquet | Needs an internet connection to load its reader library. If it fails, export the file as CSV |

---

## How the data was prepared

The dashboard expects clean data. The sample project used about 730,000 sales lines from three yearly Excel files (2024 to November 2026), prepared in Google Colab with pandas:

1. Combine every sheet of every file and detect the header row.
2. Keep only the useful columns and rename them.
3. Remove broken records and rows with invalid dates.
4. Calculate the line total as `quantity x unit price`, because the exported `Line Total` was empty for MYR rows.
5. Merge customer names so that each customer code has one name.
6. Remove exact duplicate lines (saved to an audit file first).
7. Convert USD and JPY to MYR using monthly average market rates, and create `amount_myr` and `amount_usd`.
8. Export `clean_dataset.csv` and a summarized `data.json` for the dashboard.

Put your notebook in a `notebooks/` folder if you want others to reproduce the steps.

---

## Assumptions and limitations

Please read these before relying on the numbers.

- **Booked sales.** Open and Closed documents are both counted. Open can mean "not yet shipped" or "not yet paid", and the data cannot tell the two apart.
- **Duplicates were removed** based on an identical document, part, quantity, price, date and customer. This was not confirmed against the source system, so it is an assumption.
- **Zero-priced lines are labelled replacement items.** This is a business assumption. It is not proven by the data.
- **Exchange rates are monthly market averages**, not the rates the company booked at. Totals can differ slightly from the accounting system.
- **Seasonality is indicative.** With only two full years of data, treat monthly patterns as hints, not conclusions.
- **The forecast is simple.** It is a linear trend on seasonally adjusted months. It cannot see one-off large orders, and its range will be wide with short history.
- **Rankings depend on account assignment.** Revenue is credited to the employee on the document, so an employee who manages one large account can rank high without being a broad seller.
- **Parts ignore the employee filter** in the summarized `data.json`.

---

## Privacy

- Files are read and processed in your browser. They are not sent to any server.
- If you commit a data file to a **public** repository, everyone can read it. Before publishing, remove or anonymize customer and employee names, or keep the repository private.

---

## Built with

- HTML and JavaScript (no framework)
- [Tailwind CSS](https://tailwindcss.com)
- [Chart.js](https://www.chartjs.org)
- [PapaParse](https://www.papaparse.com) for CSV
- [SheetJS](https://sheetjs.com) for Excel
- [hyparquet](https://github.com/hyparam/hyparquet) for Parquet
- Python, pandas and Google Colab for data preparation

---

## Project structure

```
.
├── index.html          # the dashboard
├── data.json           # optional: summarized data loaded automatically
├── notebooks/          # data preparation and analysis notebooks
├── docs/               # screenshots used in this README
└── README.md
```

---

## Feedback wanted

This is a learning project, and honest opinions help most. Please open an [issue](../../issues) or start a [discussion](../../discussions), and tell me what you think. Some questions I would especially like answers to:

1. **Usefulness.** Which charts or numbers would you actually use in your work, and which would you remove?
2. **Missing analysis.** What would you add? For example RFM customer segments, cohort retention, profit margin, or an employee-to-customer view.
3. **Forecast.** Is the forecast approach reasonable for this kind of data, or would you suggest a better method?
4. **Clarity.** Is anything confusing, such as labels, wording, or the way Open and Closed orders are handled?
5. **Design.** Is the layout easy to read on your screen and on a phone?
6. **Data handling.** Do the assumptions above match how you would treat duplicates, free items and exchange rates?
7. **Bugs.** Did a file fail to load? Please tell me the file type, its approximate size, and the message shown on the page.

When you report a problem, a screenshot and the first few column titles of your file (not the data itself) are enough for me to help.

---

## Roadmap

- [ ] Customer segmentation (RFM)
- [ ] Customer retention and churn view
- [ ] Margin analysis, if cost data is available
- [ ] Saved filter views
- [ ] Dark mode
- [ ] Better forecast options with error measures

---

## License

Choose a license and add it here, for example MIT.

## Author

Your name, with a link to your GitHub or LinkedIn profile.
