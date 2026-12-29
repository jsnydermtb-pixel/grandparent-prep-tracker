# Grandparent Prep Tracker

A large-print, easy-to-use inventory app for food storage and emergency supplies kept in numbered bins.

- Make a bin with a 3-digit number (001, 002, …) and an optional label like "Garage, top shelf".
- List each item and how many are in the bin. Items are sorted into Food, Water, Medical, Tools, Hygiene, Power & light and Other on their own.
- Search for any item to see which bins hold it and how many.
- **Totals** adds up the same item across every bin into one final list.
- **Add many from a photo:** copy a ready-made prompt, paste it into any AI app with a picture of the bin, then paste the AI's list back in to add everything at once.
- Track expiry dates. Anything expired or expiring within 90 days is shown on the Find screen.
- **Print** downloads an Excel spreadsheet (a master list, one sheet per bin and one per category), a large-print page, or a copyable list.

## Files

- `index.html` is the whole app: one page with its own styles and script. It uses [SheetJS](https://sheetjs.com/) from a CDN to build the spreadsheet.

## Where the data is saved

When the app runs as a Claude artifact, the list is saved to the owner's Claude account. Opened anywhere else, it saves to the browser on that device only (localStorage).
