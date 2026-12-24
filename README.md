# Najmi Hayati — Portfolio

A static website (plain HTML, CSS and a little inline styling). No build step. Works on GitHub Pages as is.

## Files
- `index.html` — Home
- `background.html` — Background (experience, education, skills, languages)
- `vaccination-site.html`, `dataplus-transcription-qc.html`, `handshake-ai.html`, `rws-audio-evaluation.html`, `micro1-video-annotation.html`, `malay-safety-prompts.html` — case studies
- `assets/` — images, the sample video, the CV PDF (`Najmi-Hayati-CV.pdf`) and the share image (`og-image.png`)
- `.nojekyll` — tells GitHub to serve the files as they are

## Upload to GitHub
1. Repository name: `najmihayaa.github.io` (your username followed by `.github.io`). Make it **public**.
2. **Add file → Upload files**. Drag in the 8 `.html` files, `README.md` and `.nojekyll`. Commit.
3. **Add file → Create new file**. In the name box type `assets/keep.txt` (typing the slash creates the folder), put any text in the file, and commit.
4. Open the new `assets` folder on GitHub, then **Add file → Upload files**. Drag in the 11 files from the `assets` folder on your computer (select the files, not the folder). Commit.
5. **Settings → Pages**: Source = Deploy from a branch, Branch = `main`, folder = `/ (root)`, Save.
6. After a minute or two, open `https://najmihayaa.github.io`.

## Update later
- Replace the CV: upload a new PDF named exactly `Najmi-Hayati-CV.pdf` into `assets/`.
- Edit text: open a file on GitHub, click the pencil icon, change the words, commit.
