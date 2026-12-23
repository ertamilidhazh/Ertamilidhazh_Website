# ஏர் – தமிழ் இதழ் · இணையதளம் (Website)

**Live:** https://ertamilidhazh.github.io/Ertamilidhazh_Website/

ஏர் தமிழ் இதழுக்கான நிலையான (static) இணையதளம். இதழ் மூன்று மாதங்களுக்கு ஒருமுறை (காலாண்டு) வெளிவரும். இதழ்களின் PDF கோப்புகள் Google Drive கோப்புறையிலிருந்து ஒவ்வொரு 5 நிமிடத்திற்கும் தானாக இணையதளத்திற்கு நகலெடுக்கப்பட்டு, பக்கம் புரட்டும் (flip book) வடிவில் காட்டப்படும்.

A static website for Er Tamil Idhazh, a quarterly magazine. A GitHub Action copies each issue's PDF from a Google Drive folder into the site every 5 minutes. The site shows it as a page-turning flip book with a zoom-to-read view (slider, typed %, pinch, Ctrl/⌘ + scroll, double-tap, fit width / fit page). Visitors load everything from the website itself, so nothing depends on Google Drive while someone is reading.

```
(repository root = website root, served by GitHub Pages)
  index.html                     home: hero, flip book + issue dropdown, about, board, submission, details, contact
  read.html                      full-page reader with the same dropdown (read.html?id=<Drive file id>, no id = latest)
  issues/                        PDFs, cover images and issues.json, written only by the sync Action
  scripts/sync_issues.py         copies new/changed PDFs from Drive, renders covers, removes deleted ones
  .github/workflows/sync-issues.yml   runs the sync every 5 minutes and on demand
  assets/js/config.js            Drive folder id
  assets/js/drive.js             reads issues/issues.json, file name → issue label
  assets/js/flipbook.js          flip-book + zoom viewer (PDF.js + StPageFlip), shared by both pages
  assets/js/home.js, reader.js   page scripts
  assets/css/style.css, assets/img/
```

---

## 1. ஒவ்வொரு இதழையும் பதிவேற்றுவது (Uploading an issue)

1. இதழின் PDF கோப்புக்கு இந்த வடிவில் பெயர் வையுங்கள்: **`ஆண்டு-மாதம்.pdf`** (மாதம் = இதழ் வெளியாகும் மாதம்)
   - `2026-12.pdf` → இணையதளத்தில் **டிசம்பர் 2026** எனக் காட்டும்
   - `2027-01 சிறப்பிதழ்.pdf` → **ஜனவரி 2027**, கீழே "சிறப்பிதழ்" எனக் குறிப்பு
2. கோப்பை Google Drive-இல் உள்ள **Article Archive** கோப்புறையில் பதிவேற்றுங்கள்.
3. சுமார் 5–10 நிமிடங்களுக்குள் அது இணையதளத்தில் "நடப்பு இதழ்" ஆகத் தோன்றும். உடனே வேண்டுமெனில்: GitHub → **Actions** → **Sync issues from Google Drive** → **Run workflow**.

குறிப்புகள்:
- PDF அளவை **25 MB-க்குள்** வைத்தால் கைப்பேசியிலும் விரைவாகத் திறக்கும்.
- ஒரு இதழை நீக்க, Drive-இலிருந்து அந்தக் கோப்பை நீக்குங்கள்; சுமார் 5–10 நிமிடங்களில் இணையதளத்திலிருந்தும் நீங்கும்.
- ஒரு இதழைத் திருத்த, Drive-இல் அந்தக் கோப்பின் மேல் வலது-கிளிக் → **File information → Manage versions → Upload new version**. இப்படிச் செய்தால் முன்பு பகிர்ந்த இணைப்புகள் தொடர்ந்து வேலை செய்யும். (நீக்கிவிட்டுப் புதிதாகப் பதிவேற்றினால் அந்த இணைப்புகள் வேலை செய்யாது.)
- கோப்புறையை முழுவதும் காலியாக்க வேண்டாம்: முதலில் புதிய PDF-ஐப் பதிவேற்றி, பிறகு பழையதை நீக்குங்கள்.

**English:**
- Name the PDF `YYYY-MM.pdf`, where MM is the month the issue comes out, optionally followed by a note (e.g. `2027-01 சிறப்பிதழ்.pdf`), and upload it to the Drive folder.
- Usually within 5–10 minutes, the sync copies it into the site (deleting it from Drive removes it just as quickly). The newest issue opens as the flip book on the home page, and older issues are in the dropdown.
- To publish immediately, open **Actions → Sync issues from Google Drive → Run workflow** on GitHub.

---

## 2. How the sync works (one-time setup is already done)

- The Drive folder is shared as *Anyone with the link → Viewer*. Keep it that way; the sync reads it as a public folder.
- Every 5 minutes, the workflow runs [scripts/sync_issues.py](scripts/sync_issues.py):
  - Lists the folder's PDFs.
  - Downloads new or changed ones into `issues/`.
  - Renders each cover to a JPEG.
  - Deletes files removed from Drive.
  - Writes `issues/issues.json`.
- If anything changed, the workflow commits it and GitHub Pages redeploys.
- **Optional API key:**
  - Without a key, the script uses Drive's public folder view and download links.
  - For extra reliability, add a key as a repository secret: **Settings → Secrets and variables → Actions → New repository secret**, name `GDRIVE_API_KEY`.
  - Create that key in Google Cloud with **API restrictions: Google Drive API** and **Application restrictions: None**. It stays private in GitHub, so it doesn't need website restrictions.
  - **Never put an API key in the website files.**
- If Google rate-limits a download, the run is marked failed and the file is retried on the next run. Issues already on the site keep working.

Run the sync yourself (Python 3; `pip install pymupdf` for covers):

```sh
python scripts/sync_issues.py
python -m http.server 8765      # then open http://localhost:8765
```

Any change pushed to `main` is published by GitHub Pages automatically.

`index.html` and `read.html` point `og:image`, `og:url` and `canonical` at the GitHub Pages address, so WhatsApp and Facebook link previews show the logo card. If you move to a custom domain, update those lines and `sitemap.xml`.

---

## 3. Content notes

All text comes from `Er Idhazh 19-10-2026.docx`, with these later changes:

- "சக நலிஞர்கள் மதிப்பாய்வு" was written as **"சக அறிஞர்கள் மதிப்பாய்வு"** (Peer reviewed).
- The bank account, copyright and website address fields were empty in the document:
  - The bank row is left out.
  - The footer reads "© 2026 ஏர் – தமிழ் இதழ்".
- The editorial board shows names, roles and affiliations only. Personal emails and phone numbers are deliberately not published; the magazine's email is the public contact.
- Subscription prices and the journal "type" line were removed on request (November 2026).
- December 2026, on request:
  - The ₹200 submission fee was removed; the site now says submitting and publishing are free.
  - The submission box shows the monthly deadline (end of the second week).
- Late December 2026, on request:
  - The magazine is now **quarterly**: the page title, descriptions, hero text and "Publishing frequency" say so. The monthly submission deadline was kept on purpose.
  - The logo ribbon now reads "ஏர் தமிழ் இதழ்" (the word மாத was taken out of the artwork and the other words re-centred). This applies to every crest size, the favicons, `apple-touch-icon.png` and `og-card.jpg`. `crest-512.png` is the master; the smaller files were made from it.
  - பா. கார்த்தீஸ்வரன் was removed from the board (his photo too).
  - Added as ஆசிரியர் குழு உறுப்பினர்: முனைவர் ஞா. செல்வராக்கு (Thiagarajar College, Madurai) and முனைவர் ச. தனலெட்சுமி (SFR College for Women, Sivakasi). Their phone numbers and emails were provided but, per the rule above, are not published.
  - திருமதி மு. காயத்ரி changed from மேலாண்மை ஆசிரியர் (managing editor) to ஆசிரியர் குழு உறுப்பினர். The board members are listed by qualification: doctorates (முனைவர்) first, then graduates. The board now has no managing editor.
- 23 December 2026, on request (handwritten note plus written list):
  - The magazine's full name is now **ஏர் காலாண்டு பன்னாட்டுத் தமிழ் இதழ்**. It appears in the header (on two lines), the hero heading, the about text, the footer and the page titles of all three pages. The logo artwork still reads "ஏர் தமிழ் இதழ்"; the longer name does not fit on the ribbon.
  - Articles must use a Unicode Tamil font. The guideline that named the 'Baamini' font now says யூனிகோட் (Unicode), and the submission box has a note: "கட்டுரையாளர்கள் கட்டுரைகளை யூனிகோட் (Unicode) எழுத்துருவில் அனுப்பவும்."
  - The line saying poetry collections are welcome was removed from the submission box. "கவிதை மற்றும் படைப்பிலக்கியம்" is still listed among the topics the magazine covers.
  - Board: முனைவர் ச. தனலெட்சுமி is துணை இணை ஆசிரியர்; முனைவர் பா. இரா. கவிதா moved to ஆசிரியர் குழு உறுப்பினர் (with முனைவர் ஞா. செல்வராக்கு); திருமதி மு. காயத்ரி is listed as மதிப்பாளர், last.
- To change any text, edit `index.html` directly. Each section is clearly marked by its heading.

## 4. Troubleshooting

| What you see | Cause and fix |
|---|---|
| A new issue hasn't appeared | Wait about 10 minutes or press **Run workflow**. GitHub sometimes starts scheduled runs late when it is busy. Check the run's log on the Actions tab; a failed download is retried on the next run. Then reload the page. |
| "இதழ்கள் இன்னும் இணையதளத்தில் சேர்க்கப்படவில்லை" | `issues/issues.json` doesn't exist yet. Run the workflow once. |
| Wrong month shown | Rename the PDF in Drive to `YYYY-MM.pdf`; the next sync updates the label. |
| Cover shows the logo instead of the first page | The sync couldn't render it; it retries on the next run. |
| Actions stopped running | GitHub pauses scheduled workflows after 60 days with no repository activity. Open Actions and re-enable the workflow. |

Libraries (loaded from jsDelivr, pinned): PDF.js 4.10.38, StPageFlip (page-flip) 2.0.7. Fonts: Arima and Hind Madurai from Google Fonts.
