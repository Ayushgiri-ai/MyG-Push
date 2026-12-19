# MyG-Push

Push ZIPs, folders and files to a GitHub repository from any phone, tablet or browser. One HTML file. No terminal, no install, no server.

## Why I built this

I work mostly from a phone and an iPad. My projects are big, and every time I changed code I had to get it onto GitHub. That was painful:

- The terminal on a phone (Termux and similar) means long commands, auth errors and a lot of typing.
- The GitHub website cannot upload a folder from a phone.
- AI assistants give me the result as a **ZIP**, with an extra wrapper folder inside. Uploading it the usual way put everything one folder too deep.
- When I uploaded a folder or an unzipped ZIP with **100+ files**, I kept hitting limits and the upload failed halfway.
- I did not want to give my access token to an app I cannot read.

So I built MyG-Push to solve exactly this for myself. If you have the same problem, feel free to use it. If you don't, no problem.

## How it solves it

- **Pick a ZIP and it unzips in the browser.** It shows the real folder structure and removes the extra wrapper folder, so your files land where you want them (for example the repo root).
- **You choose where everything goes.** A review screen shows the final structure before anything is uploaded. You can change the destination of each folder, or leave out single files.
- **Only real changes are pushed.** Files that are identical to what is already in the repo are skipped. In my first real test, a 372-file ZIP pushed only the 7 files that had changed.
- **Big uploads are split into batches** (100 files per commit by default) and small text files are sent in bulk, so GitHub's limits are not hit. If GitHub slows you down, it waits and retries.
- **Your token stays in your browser.** It is only ever sent to `api.github.com`. The whole app is one readable file you can check yourself.

## Other features

- Folder upload, file upload, ZIP upload (drag and drop on desktop)
- See your repo's file tree, search it, set any folder as the destination
- Rename or move files and folders without re-uploading them
- New file, new folder, edit text files in the browser
- See exactly what changed in a file before you push
- Secret guard: warns if a file looks like a key or token (`.env`, private keys, `ghp_...`)
- Ignore patterns (`*.log, dist/`), `node_modules` skipped by default
- Push to a new branch and open a pull request
- Undo your last push
- Creates the first commit for an empty repository
- Works on workflow files (`.github/workflows`) if your token allows it
- Light and dark theme, built for touch screens
- Device check: shows what your browser supports and gives a report you can paste into an issue

## How to use

1. Open the page.
2. Paste your **personal access token** and the **repository URL**, then tap **Connect and crawl**.
3. Tap **ZIP**, **Folder** or **Files** and choose what to upload.
4. Check the review screen, then tap **Add to staging**.
5. Tap **Commit and push**.

## Host it on GitHub Pages

1. Put `index.html` and `README.md` in a repository.
2. Repository **Settings → Pages**, source: branch `main`, folder `/ (root)`.
3. Open `https://<your-username>.github.io/<repository-name>/`.

Tip: on a `github.io` address, do not tick "Remember the token". Browser storage is shared by every page under the same `github.io` name.

## Creating a token

GitHub → Settings → Developer settings → Personal access tokens → **Fine-grained tokens** → Generate new token.

- Repository access: only the repository you want to push to
- Permission: **Contents: Read and write**
- Add **Workflows: Read and write** only if you push `.github/workflows` files
- Set an expiry date

A classic token with the `repo` scope also works (add `workflow` for workflow files).

## Folder upload on different devices

Folder upload needs a fairly new browser: Chrome on Android (version 132 or newer), Safari on iPhone/iPad (iOS 18.4 or newer), and desktop browsers. On older versions use the **ZIP** button, which works everywhere. Some folder pickers hide dot-folders like `.github`; a ZIP always includes them. The **Device check** at the bottom of the page shows what your browser supports.

## Limits

- Files over 100 MB are not accepted by GitHub (use Git LFS).
- ZIP64 and password-protected ZIPs are not supported; ZIPs larger than 600 MB when unpacked are refused.
- GitHub allows only a limited number of write requests per minute and per hour. A few hundred text files are fine; thousands of binary files should be split across sessions.
- Changing `.github/workflows` files needs the workflow permission on your token.

## Status

I use this myself on an iPad. The core flow (ZIP, review, push) has worked on a real 372-file project. The newer features (move, diff, undo, secret guard and others) were tested with automated tests against a simulated GitHub API, not yet on every real device. If something breaks on yours, please open an issue and paste the Device check report.

## License

MIT