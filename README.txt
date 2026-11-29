MONTHLY EXPENSES TRACKER - private phone app
============================================

1. PUT IT ONLINE (once, about 5 minutes)
   Upload this whole folder to a free static host that serves over https.
   - Netlify Drop: app.netlify.com/drop - drag this folder onto the page.
   - Cloudflare Pages or GitHub Pages also work.
   Keep the file named _headers in the folder. Netlify and Cloudflare Pages read it
   and switch on the security rules (they stop other sites framing the app, block
   injected code and force https). GitHub Pages ignores that file; the app still
   enforces most of the same rules itself.
   Turn on two-step sign-in on the host account so nobody else can replace the app.

2. ADD IT TO YOUR PHONE
   iPhone (Safari): open the address, tap Share, then "Add to Home Screen".
   Android (Chrome): open the address, tap the menu, then "Install app".

3. FIRST OPEN
   Create a passcode (at least 8 characters; a few unrelated words is best).
   It encrypts everything stored on the phone. If you forget it the data cannot be
   recovered, so download a backup.

4. BRING YOUR DATA ACROSS
   Tap the badge at the top, then "Restore from backup", choose my-data.json and
   tap "Replace my data". Afterwards DELETE my-data.json from your phone, email and
   downloads: it is not encrypted. From then on use "Download backup", which makes
   an encrypted file that needs your passcode.

WHAT PROTECTS YOUR DATA
 - No server and no online database. Your figures never leave the phone.
 - Everything stored is encrypted with AES-256-GCM. The key comes from your
   passcode (PBKDF2, 600,000 rounds) and is never saved.
 - The app locks after 3 minutes idle, after 30 seconds in the background, or when
   you tap Lock. Wrong passcodes are slowed down after 3 tries.
 - Strict content rules (CSP) stop any code that is not part of the app from running.
   The app makes no requests to other websites and loads no outside fonts or scripts.
 - Backup files are encrypted. Files you restore are checked and cleaned first.

WHAT IT CANNOT PROTECT AGAINST
 - A weak or shared passcode, someone watching you type it, or malware on the phone.
 - Anyone with your host account being able to publish a changed app. Use 2-step sign-in.
 - Losing the phone without a backup, or forgetting the passcode.
Use your phone's own screen lock and keep its software up to date.
