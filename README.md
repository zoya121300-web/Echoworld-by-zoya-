# EchoWorld
Static site (HTML, CSS, JavaScript). No build step. Upload `index.html`, `vercel.json` and `README.md` to GitHub, then import the repo in Vercel.

## Optional setup (top of the script in index.html)
- `GCID`: OAuth Web Client ID for "Continue with Gmail" (Google Cloud Console > Credentials; add your site URL under Authorized JavaScript origins).
- `CONTACT_EMAIL`: your email, shows a Contact button in the footer.

## Use
Sign up, open Settings, paste your access key (created in Google AI Studio), choose an engine and start chatting.

## Notes
- Accounts, chats, settings and keys are stored in the visitor's browser only. Cross-device sync, a files library, email password reset and server-side security need a backend (Node/Express + a database).
- Default engine: gemini-3.8-flash. If it fails, the app tries the other engines automatically.
