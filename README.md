# Fatata & Adhec — Digital Wedding Invitation

Mobile-first static invitation for GitHub Pages. Frontend: HTML/CSS/JS. RSVP and public wishes: Google Sheets + Google Apps Script.

## Repository files
Keep the existing asset folders and case-sensitive names:
- images/Background.png, cover.png, bride.jpeg, groom.jpeg, couple-photo.jpeg
- decorations/orchid-pink.png, orchid-yellow-violet.png, orchid-lightgreen-olive.png
- musics/Banda Neira - Sampai Jadi Debu.mp3

## Configure Google Sheets
1. Create a Google Spreadsheet and copy its ID from the URL between /d/ and /edit.
2. Open Extensions > Apps Script.
3. Paste google-apps-script/Code.gs into the editor.
4. Replace PASTE_GOOGLE_SHEET_ID_HERE in Code.gs.
5. Deploy > New deployment > Web app; Execute as Me; Who has access Anyone.
6. Authorize and deploy; copy the /exec URL.
7. Paste it into appsScriptUrl in config.js and commit.

The script creates a tab RSVP with columns Timestamp, Full Name, Attendance, Guest Count, Wishes, Publish. Set Publish to NO to hide a message while retaining the RSVP. The sheet should remain private.

## GitHub Pages
Repository Settings > Pages > Deploy from a branch > main > /(root) > Save.
Expected URL: https://rsyd1001.github.io/digital-wedding-assets/

## Edit details
Edit config.js for names, countdown date, venue, calendar, Apps Script URL, and gift details. Countdown is 24 May 2027 at 07:00 WIB. Calendar event currently spans 07:00–16:00 WIB. Event schedule in the page is Akad 08:00–11:00 and Reception 13:00–16:00 WIB.

## Notes
- Mobile browsers block autoplay until the guest taps Open Invitation.
- RSVP uses no-cors POST, so browser confirmation means the request was dispatched, not independently verified by the browser. Test a submission in the Sheet.
- Public wishes are loaded via JSONP and refresh every 30 seconds.
- Before sharing, replace bank placeholders and verify all image/audio assets are real files, not empty uploads.
- Ensure you have permission to use the background music.
