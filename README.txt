SIP OR SIN - Vercel deployment

This is a static website. No build command or framework is required.

Option A: GitHub + Vercel
1. Create a new GitHub repository (for example sip-or-sin).
2. Upload index.html to the repository root.
3. Sign in to Vercel and choose Add New > Project.
4. Import the GitHub repository.
5. In project settings use:
   Framework Preset: Other
   Build Command: leave blank
   Output Directory: . (or leave the default if Vercel detects static files)
6. Deploy. Vercel will give you a public https://...vercel.app URL.

Option B: Vercel CLI
1. Install Node.js and the Vercel CLI.
2. Open a terminal in this folder.
3. Run: vercel
4. Follow the prompts, then run: vercel --prod

The game runs entirely in the browser and stores no player data on a server.
