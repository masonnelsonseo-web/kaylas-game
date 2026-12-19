# The Secret of Whistle Creek Ranch

A point-and-click ranch mystery, made for Kayla.

## What's in this folder

- `index.html`: the whole game
- `art/`: every painting, portrait, close-up and icon (108 files)
- `snd/`: sound effects and background loops (11 files)
- `manifest.webmanifest`: lets phones and tablets add the game to the Home Screen with the horseshoe icon

Keep the folder together. The game needs `art` and `snd` next to `index.html`.

## Put it online with GitHub Pages

1. Unzip this file.
2. On GitHub, create a new public repository, for example `whistle-creek`.
3. GitHub's web uploader takes at most 100 files per upload, and `art` has 108, so upload in three rounds:
    1. **Add file > Upload files.** Drag in `index.html`, `manifest.webmanifest`, `README.md` and the `snd` folder. Commit.
    2. **Add file > Create new file.** Type `art/keep.txt` as the name, put any word in it, and commit. This makes the `art` folder.
    3. Click into the `art` folder on GitHub, then **Add file > Upload files**. Select about half the pictures from your unzipped `art` folder, drag them in and commit. Repeat with the other half.
4. Check that `index.html` sits at the top of the repo, not inside a subfolder.
5. Go to **Settings > Pages**, set Source to "Deploy from a branch", pick `main` and `/ (root)`, and save.
6. After a minute or two the game is live at `https://<your-username>.github.io/whistle-creek/`.

GitHub Desktop skips the 100-file limit if you'd rather drag the whole folder in at once.

Open the link yourself first and click Begin the case to make sure everything loads.

## Saving

The game saves after every action and offers Continue when she comes back. Progress lives in the browser she plays in, so:

- She should keep playing on the same device and browser.
- Private or incognito windows don't keep progress.
- Clearing browser history or website data erases the save.

## Changing things later

- `GIFT` near the top of the script in `index.html` sets the "Made especially for" and "With love from" lines and the note on the title screen and in the credits.
- To swap a picture, replace the file in `art/` with one of the same name.
- After any change, upload the changed files to the repo again. Her link stays the same.
