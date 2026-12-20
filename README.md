# SCRUM-34 · Transactions table layout · before / after

Static design preview for SCRUM-34 ("widen Description column and compact classification columns").

- **Before** — the current production table CSS, copied verbatim.
- **After** — proposed plan 1: `table-layout: fixed` + `<colgroup>` widths for the compact columns, Description takes the remaining space, tighter padding on classification columns, sub-category picker `min-width` removed inside the table, Date/Month no longer wrap, and a keyboard/touch-accessible *Show more* for genuinely long descriptions.

Pick a viewport (768 / 1024 / 1280 / 1440 / 1920): each table is rendered at the container width the live app gives it at that browser width (measured), and live metrics show Description width, truncation counts, date wrapping and horizontal scroll.

All transaction data on the page is synthetic.

Single file, no build: open `index.html`.
