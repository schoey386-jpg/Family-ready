# Family Ready: put it online for free (about 15 minutes, from your phone)

You'll get a link like **https://yourname.github.io/family-ready/** that anyone can open.
No accounts are needed for the people you share it with, and nothing costs money.

## 1. Unzip the files
In the **Files** app (iPhone) or **Files by Google** (Android), tap the zip to unzip it.
You'll get a folder with these files:
`index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `README.md`

## 2. Make a free GitHub account
Go to **github.com/signup** and follow the steps. Pick a short username: it becomes part of your link.

## 3. Create the website's home
1. Tap **+** (top right) › **New repository**.
2. Name it `family-ready`.
3. Choose **Public** (GitHub's free websites need this; your families' data is never stored here, only the app).
4. Tap **Create repository**.

## 4. Upload the files
1. On the new page, tap **uploading an existing file** (or **Add file › Upload files**).
2. Tap **choose your files**, open the unzipped folder, and select **all 8 files**. You can add them in a few goes if your phone only lets you pick some at a time.
3. Tap **Commit changes**.

## 5. Switch the website on
1. Tap **Settings** (on a phone, it may be under the **⋯** menu).
2. Tap **Pages** in the left-hand list.
3. Under **Branch**, choose **main** and **/ (root)**, then tap **Save**.
4. Wait a minute or two and refresh. A box appears saying **Your site is live at https://yourname.github.io/family-ready/**.

## 6. Share it
Send the link to your testers on WhatsApp or text. Tell them:
> Open the link, then tap **Share › Add to Home Screen** (iPhone, in Safari) or **⋮ › Add to Home screen / Install app** (Android, in Chrome).
> It then opens like a normal app, works offline, and the live barcode scanner uses your camera.

## Optional: founding-families sign-up
1. Make a free **Google Form** (forms.google.com) asking for name and email.
2. Tap **Send › link icon**, copy the link.
3. In GitHub, open `index.html`, tap the **pencil** to edit, and find the line
   `const FOUNDERS_LINK='';`
   near the top of the script. Paste your link between the quote marks, e.g.
   `const FOUNDERS_LINK='https://forms.gle/abc123';`
4. Tap **Commit changes**. The banner and **Join the list** button appear on the site.

## Updating the app later
Replace `index.html` with the new version (Add file › Upload files, same name) and, in `sw.js`,
change `family-ready-v1` to `family-ready-v2` so phones pick up the update.

## What testers should know
- Everything they enter stays on their own phone. Nothing is sent to you.
- Barcode numbers are looked up in **Open Food Facts**, a free public database. If a product is missing, they can type in the label and it's saved on their phone.
- To use the same family on two phones: **Family › Copy my family code**, send it, and paste it on the other phone.
- Always check the label on the pack, especially for allergies.
