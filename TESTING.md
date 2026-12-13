# Testing

## Manual acceptance checklist
- Add a synthetic record, reload, edit and delete it.
- Search by title and filter by reading status.
- Export JSON, delete a record and restore it by importing the backup.
- Import invalid JSON and verify existing records remain intact.
- Export CSV with commas, quotes, newlines and formula-like values; inspect in a text editor before opening in a spreadsheet.
- Generate a weekly report after editing a record.
- Check layout on mobile Safari and desktop Chromium.

## Known limitations
Browser-local storage is not synchronized across devices. DOI metadata is not automatically fetched. Import retains existing records with matching IDs. Browser end-to-end tests have not yet been run.
