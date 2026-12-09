# Google Sheets templates

Templates for the three Google Sheets extensions of GoodBarber. Each extension turns a shared Google Sheet into a section of your app.

| Extension | Section | Template | Required columns |
|---|---|---|---|
| Google Sheets, events | Calendar | `events-<language>.csv` | Title, Start date |
| Google Sheets, map | Map | `map-<language>.csv` | Title, Coordinates |
| Google Sheets, articles | Articles | `articles-<language>.csv` | Title |

Each template exists in English (`en`), French (`fr`), Spanish (`es`), Italian (`it`), Portuguese (`pt`), German (`de`) and Dutch (`nl`). It holds the header row and one example row.

## Use a template

1. Open the template in your language and download it with "Download raw file".
2. In Google Sheets, create a blank spreadsheet, choose File › Import, then the Upload tab, and select the file.
3. Replace the example row with your own rows: one row per event, place or article.
4. Share the sheet: Share › General access › "Anyone with the link", as Viewer. Anyone who has the link can read the sheet, so only put in it what your app publishes.
5. Open the tab of your rows, copy its address from your browser and paste it into the "Link to the Google Sheets spreadsheet" field of the section.

## Rules

- Keep the column headers of the template. The extension finds each column by its header, in any order, and only knows the headers of the seven languages above. A column with another header is ignored.
- Dates: `2027-06-21` or `21/06/2027`, never the month first. Event times are read in the time zone of the Time zone column (`Europe/Paris`), and in UTC when it is empty.
- Coordinates: latitude and longitude in one column, `48.8566, 2.3522`.
- Images: a direct link to an image file (`https://…/photo.jpg`). A Google Drive sharing link does not display.
- Up to 2,000 rows per tab, one tab per section. Changes reach the app in about 30 minutes.
