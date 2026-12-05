# JARVIS v1 — free iPhone dashboard

This is a static, no-subscription starter dashboard. It does not contain an AI model or connect to iCloud data automatically. It launches existing apps/services and stores your task list and notes locally in the browser on the device.

## Files
- `index.html` — dashboard and local task/notes features
- `manifest.json` — home-screen web app settings
- `sw.js` — basic offline cache
- `icon.svg` — app icon

## Publish free with GitHub Pages (using only your iPhone)
1. In Safari, sign in or create a free account at https://github.com.
2. Tap **+** then **New repository**.
3. Name it `jarvis-dashboard`. Choose **Public**. Create the repository.
4. Open the new repository and choose **Add file** → **Upload files**.
5. Upload all four files from this ZIP (extract it in the iPhone Files app first).
6. Commit the upload to the `main` branch.
7. In the repository, open **Settings** → **Pages**.
8. Under **Build and deployment**, choose **Deploy from a branch**.
9. Choose branch `main`, folder `/ (root)`, then **Save**.
10. Wait for GitHub Pages to publish. The Pages screen will show your site address, usually `https://YOUR-USERNAME.github.io/jarvis-dashboard/`.
11. Open that address in Safari. Tap the **Share** button → **Add to Home Screen** → **Add**.
12. Launch JARVIS from the new Home Screen icon.

## iPhone notes
- If the ZIP is in Files: tap it once to extract it. In GitHub's upload flow, select the four extracted files.
- You need to upload the files to the repository root, not a nested folder.
- `calshow://` and `shortcuts://` are iPhone app links. If a link does not open on your iOS version, open the relevant Apple app directly.
- Tasks and notes use browser local storage on this device. They do not sync to iCloud and can be lost if Safari website data is cleared. Do not store passwords or sensitive information here.
- For voice input, tap a text field and use the microphone on the iPhone keyboard (if Dictation is enabled).
- The ChatGPT and Claude buttons open their websites. Use the native apps for their voice features.
- No OpenAI or Anthropic API key is used. This means the dashboard cannot run AI requests in the background or read your calendar/email by itself.

## Suggested next step: Apple Shortcuts
After publishing, create a Shortcut called `JARVIS Briefing`:
1. Open **Shortcuts** → **+**.
2. Add **Find Calendar Events** and set the date range to Today.
3. Add **Find Reminders** (or **Find Reminders** with due date Today, depending on your iOS version).
4. Add **Text** and write a short heading such as `My calendar and reminders today:`.
5. Add **Combine Text** or **Quick Look** to review the results.
6. Add **Open App** → ChatGPT if you want to continue the briefing there.

Apple changes Shortcuts action names and permissions across iOS versions. You may need to grant Calendar and Reminders access the first time. The shortcut does not send anything or make changes to your calendar. Review the details before sharing them with an AI app.

## Privacy and limitations
GitHub Pages hosts the static website publicly. Do not put private notes, API keys, passwords, personal documents or secrets into the repository. The notes and tasks you enter in the running site are stored locally in that browser, not in the GitHub repository. Avoid using this starter on a shared device.
