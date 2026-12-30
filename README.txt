AUTOMATIC GITHUB STORAGE SETUP

1. Upload github-sync.js to the root of isaha8/daily-routine. Also upload daily-routine-storage.js from the earlier answer.
2. In index.html, before </body>, add:
   <script src="daily-routine-storage.js" defer></script>
   <script src="github-sync.js" defer></script>
3. Create a Cloudflare Worker and paste worker.js as its source. Deploy it.
4. In Cloudflare Worker Settings > Variables and Secrets, create two SECRET bindings:
   GITHUB_TOKEN: a fine-grained GitHub personal access token limited to isaha8/daily-routine with Contents read/write permission.
   SYNC_PASSWORD: a strong unique password (not your GitHub password).
5. Replace PASTE_YOUR_WORKER_URL_HERE in github-sync.js with your deployed HTTPS Worker URL. Commit the change.
6. On the website enter your SYNC_PASSWORD and click Connect and restore. Keep this password private.
7. Check data/routine-history.json in GitHub after checking a task.

IMPORTANT: GitHub token and SYNC_PASSWORD must only be Worker secrets, never committed to GitHub or placed in browser JavaScript.
This is a starter single-user solution. It saves after checkbox changes and requires reconnecting after page reload. It does not provide robust concurrent-device conflict resolution or guaranteed background delivery. If your existing app uses non-checkbox controls, adapt the capture function to its task model. GitHub Pages files and commits are public if your repository is public, including routine-history.json. For private routine history use a separate private data repository and change the worker REPO constant.
