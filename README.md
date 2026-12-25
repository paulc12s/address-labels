# Address labels

Turns a list of addresses into a PDF for printing on Avery label sheets:

- **18663**: 2" × 4", 10 per sheet
- **18660**: 1" × 2⅝", 30 per sheet

It is a single HTML page with nothing to install. Addresses stay in your browser: the page's content security policy blocks network requests.

## Use

1. Open `index.html` in a browser.
2. Paste cells from Google Sheets or Excel, or open a `.txt`, `.csv` or `.tsv` file. In plain text, put a blank line between addresses.
3. Check the preview and any flagged addresses, then click **Download PDF**.
4. Print at 100% / Actual Size, not "Fit to page".

Before using label sheets, print one page on plain paper with **Print label outlines** on and hold it against a sheet. If it is off, use the nudge settings.

## PDF contents

- **Graphics**: any installed font, stored as 600 dpi images.
- **Text**: small, selectable PDFs in Helvetica, Times or Courier. A label with characters those fonts lack is stored as graphics.

## Address checks

- **US**: ZIP format and state, missing parts, ZIPs that don't fit other addresses in the same city, and different names at one address.
- **UK**: the postcode district must belong to the post town. A **Fix** button rewrites the label in Royal Mail layout (street, TOWN, POSTCODE, UNITED KINGDOM).
- **Other countries**: the country must be alone on the last line. A **Fix** button moves it there in capitals.

UK postcode districts and post towns come from Wikipedia's [List of postcode districts in the United Kingdom](https://en.wikipedia.org/wiki/List_of_postcode_districts_in_the_United_Kingdom) (CC BY-SA 4.0).

## Limits

- 2,000 addresses per PDF.
- Address checks are offline. They catch missing or inconsistent parts, such as a ZIP code in the wrong state or a UK postcode that doesn't belong to the town, but cannot tell whether an address exists.
- Tested in Chrome on macOS.
