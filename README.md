# EchoWorld
Ask anything. Learn everything.

Static site (no build step). Upload these files to a GitHub repo, import the repo in Vercel, and deploy.

## Setup
1. Open `index.html` and set `GOOGLE_CLIENT_ID` at the top of the script (needed only for "Continue with Google").
   Create one at https://console.cloud.google.com/apis/credentials (OAuth client ID, Web) and add your Vercel domain under Authorized JavaScript origins.
2. Deploy. Each visitor pastes their own Gemini API key(s) in Settings.

## Notes
- Model: gemini-2.5-flash (default).
- Accounts are stored in the visitor's browser only (no server). For shared accounts across devices, add a backend such as Firebase Auth or Supabase.

Developed by Founder Zoya Naeem, BS Artificial Intelligence Student, University of Kotli.
