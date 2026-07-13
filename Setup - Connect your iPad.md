# 📱 Setup — Connect your iPad to this vault

This vault lives in the GitHub repo **`gohjiajun2007/gohjiajun`**. Claude Code
reads and writes notes here and pushes them. To see them on your iPad (and to
send your own notes back to Claude), your iPad's Obsidian needs to sync with
that repo over git.

Pick **one** of the two methods below. Method A is a single app and is the most
direct. Method B is more robust if you hit sync trouble.

---

## Method A — Obsidian Git plugin (recommended, one app)

**You'll need:** the Obsidian app + a GitHub access token.

### 1. Make a GitHub access token
On any browser (iPad is fine):

1. Go to **github.com → Settings → Developer settings → Personal access tokens
   → Fine-grained tokens → Generate new token**.
2. **Repository access:** Only select repositories → `gohjiajun2007/gohjiajun`.
3. **Permissions → Repository permissions → Contents → Read and write.**
4. Generate, then **copy the token** (starts with `github_pat_...`). You won't
   see it again — paste it somewhere safe for the next step.

### 2. Set up Obsidian on the iPad
1. Install **Obsidian** from the App Store and open it.
2. Tap **Create new vault** → name it `gohjiajun` → store "On my iPad" (or
   iCloud). Leave it empty.
3. **Settings (gear) → Community plugins → Turn on community plugins**
   (disables Restricted Mode).
4. **Browse → search "Obsidian Git" → Install → Enable.**

### 3. Point the plugin at this repo
1. **Settings → Obsidian Git → Authentication/Commit Author:**
   - **Username:** `gohjiajun2007`
   - **Password/Personal access token:** paste the token from step 1.
2. Open the **command palette** (swipe down on the note area, or the command
   icon) → run **"Obsidian Git: Clone an existing remote repo"**.
3. Paste the repo URL:
   ```
   https://github.com/gohjiajun2007/gohjiajun.git
   ```
4. Follow the prompts (depth: "no", i.e. full clone is fine for a small vault).
   It downloads all the notes into this vault.

### 4. Turn on automatic sync
In **Settings → Obsidian Git**:
- **Pull on startup:** on
- **Auto pull interval (minutes):** `5`
- **Auto push (commit) interval (minutes):** `5` (or push manually via the
  command palette → "Obsidian Git: Commit and push")

That's it. Now: Claude pushes → your iPad auto-pulls; you edit → your iPad
auto-pushes → Claude sees it next session.

---

## Method B — Working Copy (most robust)

If the plugin misbehaves, use **Working Copy** (a dedicated iOS git app):

1. Install **Working Copy** from the App Store.
2. In Working Copy: **+ → Clone repository →**
   `https://github.com/gohjiajun2007/gohjiajun.git`, and sign in to GitHub
   (or use the token above).
3. In Working Copy, open the repo → **⋯ → Setup Folder Sync / "Link
   repository to a folder"** and link it into the **Obsidian** app's folder
   (via the Files app). Name the folder `gohjiajun`.
4. In Obsidian → **Open folder as vault** → pick that `gohjiajun` folder.
5. Sync by pulling/pushing in Working Copy (it can auto-pull on open). Working
   Copy also has a Shortcuts action you can automate.

---

## Quick test that it worked

1. Ask Claude Code: *"Add a note in Claude/ called `ping` that says hello."*
2. Claude writes it and pushes.
3. On the iPad, pull (Method A auto-pulls within ~5 min; or run "Obsidian Git:
   Pull"). You should see **Claude/ping.md** appear. 🎉

## Troubleshooting

- **"Authentication failed":** the token is wrong/expired or lacks
  **Contents: Read and write** on this repo. Regenerate and re-enter it.
- **Merge conflict:** you edited the same note on iPad and via Claude at once.
  Obsidian Git will flag it; open the file and keep the correct version.
- **Nothing syncing:** check the repo URL ends in `.git` and that auto pull/push
  intervals are set (Method A) or that you actually pulled (Method B).
