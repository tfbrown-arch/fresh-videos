# r/indieheads Fresh Videos — self-updating

A static site listing YouTube videos from r/indieheads `[FRESH VIDEO]` posts.
New videos get added with **one click** instead of the old "visit Reddit,
copy JSON, paste into the app" routine — no Reddit API approval needed.

## How it works

- `index.html` is the app. On load it fetches `data.json` (same origin, no
  CORS issues) and renders the list. "Watched" status and anything added
  through the manual Import box live in your browser's `localStorage` —
  there's no backend, so that state is per-browser/per-device.
- `data.json` holds the current videos/dates/scores, seeded with your
  existing 123 videos.
- `bookmarklet/` has a one-click bookmarklet: run it while you're on the
  Reddit search page you already use today, and it reads that page's JSON
  (using your already-logged-in Reddit session — no API key needed) and
  pushes any new videos directly into `data.json` on GitHub via GitHub's
  API. That push auto-redeploys the GitHub Pages site within seconds.
- `.github/workflows/update-videos.yml` + `scripts/fetch_new_videos.py` are
  a **dormant, optional upgrade path** for later: a scheduled GitHub Action
  that would do this with zero clicks at all, using Reddit's official OAuth
  API. It's inactive right now because Reddit currently requires manual
  approval for new API access, which is unreliable for small personal
  projects (see "Path B" below). Ignore this folder unless/until that
  changes for you.

## One-time setup (about 10 minutes)

### 1. Create the GitHub repo and turn on Pages

1. Go to <https://github.com/new>, create a **public** repo (Pages' free
   tier requires public for personal accounts), e.g. `indieheads-fresh-videos`.
2. Upload the contents of this folder — easiest via **Add file → Upload
   files** on the repo's GitHub page (drag in `index.html`, `data.json`,
   `README.md`, and the `.github` and `bookmarklet` folders), committed to
   `main`. Or with git:

   ```bash
   cd fresh-videos-automation
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
   git push -u origin main
   ```

3. **Settings → Pages → Build and deployment → Source**: choose **Deploy
   from a branch**, branch **main**, folder **/ (root)**. Save. You'll get a
   URL like `https://YOUR_USERNAME.github.io/YOUR_REPO/` — bookmark that as
   your new app link.

### 2. Create a GitHub Personal Access Token (for the bookmarklet)

The bookmarklet needs permission to write to just this one repo.

1. Go to <https://github.com/settings/personal-access-tokens/new>
   (fine-grained tokens — more secure than a classic token since you can
   scope it tightly).
2. **Repository access**: "Only select repositories" → pick your new repo.
3. **Permissions → Repository permissions → Contents**: set to **Read and
   write**. Leave everything else as "No access."
4. Set an expiration (e.g. 90 days — you'll just generate a new one and
   update the bookmarklet when it expires).
5. Click **Generate token** and copy it immediately (GitHub only shows it
   once).

### 3. Install the bookmarklet

1. Open `bookmarklet/bookmarklet.txt` in this folder — it's one long line
   starting with `javascript:`.
2. Copy its full contents, then do a find-and-replace on your copy (any text
   editor works) for these three placeholders:
   - `YOUR_GITHUB_USERNAME` → your GitHub username
   - `YOUR_REPO_NAME` → the repo name from step 1 (e.g. `indieheads-fresh-videos`)
   - `YOUR_GITHUB_PERSONAL_ACCESS_TOKEN` → the token from step 2
3. Create a new bookmark in your browser (any browser/bookmarks bar works —
   right-click the bookmarks bar → **Add page**, or similar). Name it
   something like "Check for new videos". For the URL/address field, paste
   your edited script (the whole `javascript:...` line).

`bookmarklet/fetch-and-push.js` has the same script unminified and commented,
in case you'd rather read or tweak the logic before minifying it yourself.

### 4. Use it

Whenever you want to check for new videos:

1. Go to the same URL you use today:
   `https://old.reddit.com/r/indieheads/search.json?q=%5BFRESH+VIDEO%5D&restrict_sr=on&sort=new&t=all&limit=100`
   (must be **old.reddit.com** specifically, and you need to be logged in —
   same as your current manual process).
2. Click the bookmarklet.
3. You'll get an alert saying how many videos were added (or that there was
   nothing new). Your GitHub Pages site updates within a few seconds.

## Security notes

- The personal access token lives in your browser's bookmark — anyone with
  access to your browser profile could read it. That's why it's scoped to
  read/write on just this one repo's contents, nothing else, and set to
  expire.
- The bookmarklet refuses to run anywhere except `old.reddit.com`, so it
  can't accidentally leak your token by running on the wrong page.

## Path B: if you ever get Reddit API approval

If you file Reddit's developer access request (see their Responsible
Builder Policy) and it's approved, you can switch to fully automatic
updates with zero clicks:

1. Register a Reddit "script" app at reddit.com/prefs/apps once you have
   approval — note the client ID and secret.
2. In your repo: **Settings → Secrets and variables → Actions**, add
   `REDDIT_CLIENT_ID`, `REDDIT_CLIENT_SECRET`, and optionally
   `REDDIT_USER_AGENT` (e.g. `github-actions:indieheads-fresh-videos:v1.0
   (by /u/YOUR_USERNAME)`).
3. In `.github/workflows/update-videos.yml`, uncomment the `schedule:`
   block.
4. Test via **Actions → Update Fresh Videos → Run workflow**.

From then on it updates itself daily with no bookmarklet clicks needed.

## If you ever want to go back to fully manual import

The **Manual Import** button in the header still works exactly like the
original app — paste Reddit search JSON and it merges in the same way,
stored locally alongside everything else.
