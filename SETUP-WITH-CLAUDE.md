# Set up my own copy of Adventurer's Ledger

**For the person:** give this file to Claude and say "Set this up for me". Claude Code (in the terminal or the Claude desktop app) works best, because it can run the steps itself.

**For Claude:** the rest of this file is for you.

## Goal

The user wants their own independent copy of https://github.com/Jiggle-89/adventurers-ledger, a D&D 5e character sheet, to change however they like. You're done when:

1. They have their own copy of the code.
2. It opens in their browser and a test character survives a page reload.
3. If they want it online, it's live at their own link.
4. They know how to ask you for changes and how to back up characters.

## How to work

- Assume the user may not be a programmer. Do the steps you can do yourself, and explain the rest one step at a time in plain language.
- Check what's already installed before installing anything, and ask before you install a program.
- Let the user do sign-ins, account creation and passwords themselves.
- Ask before making anything public.
- The original belongs to someone else. Never push, open a pull request or file an issue there unless the user asks.
- If you can't run commands or save files here, use "If you can't run commands" below.

## Step 1: Ask two questions

Ask these together, then continue:

1. **Where do you want to use it?**
   - **Only on this computer:** simplest. Characters save in that browser.
   - **On the web with GitHub Pages:** free, with a public link. Characters save separately in each browser.
   - **As a Claude artifact:** characters save to their Claude account, and "Read with Claude" can turn a class PDF into a custom class. Needs a Claude account and a tool that can publish artifacts from files.
2. **Do you have a GitHub account, or want one?** GitHub Pages needs one. The other two choices don't, but it's a good way to back up changes.

If they're unsure, start with "only on this computer". They can publish later.

## Step 2: Get the code

Run `git --version` and `gh --version` to see what's available. Pick a folder with the user, and don't overwrite one that exists.

**With GitHub and `gh`:** run `gh auth status`. If they aren't signed in, have the user run `gh auth login` and follow the prompts. Then:

```
gh repo fork Jiggle-89/adventurers-ledger --clone
cd adventurers-ledger
gh repo set-default --view
git remote -v
```

`origin` must be the user's account and `upstream` must be `Jiggle-89`. So that later `gh` commands act on their fork, run `gh repo set-default THEIR-USERNAME/adventurers-ledger`.

**With GitHub but no `gh`:** have the user open https://github.com/Jiggle-89/adventurers-ledger/fork and press **Create fork**, then run `git clone https://github.com/THEIR-USERNAME/adventurers-ledger.git`.

**Without GitHub:** run `git clone https://github.com/Jiggle-89/adventurers-ledger.git`, then `git remote rename origin upstream` inside the folder. Without git, download and unzip https://github.com/Jiggle-89/adventurers-ledger/archive/refs/heads/main.zip.

Then read `CLAUDE.md` in the folder.

## Step 3: Run it and check it

In the project folder, start a local server in the background:

```
python -m http.server 8000
```

If `python` isn't found, try `python3` or `py`. With Node.js, `npx --yes http-server -p 8000` also works. If port 8000 is busy, use another port. Don't open `index.html` directly from disk, because the browser will block its other files.

Open http://localhost:8000 and check, or ask the user to check:

1. The character sheet appears.
2. Type a character name, wait a few seconds and reload. The name is still there.
3. "Browse spell list" opens and shows spells.

The address only works while the server is running. Tell the user how to start it again: they can ask you, or run the same command.

## Step 4: Put it online (only if they chose to)

### GitHub Pages

Tell the user the page and its code will be public, and get a yes. Then:

```
gh api -X POST repos/THEIR-USERNAME/adventurers-ledger/pages -f "source[branch]=main" -f "source[path]=/"
```

Or have them open their fork on GitHub, then **Settings > Pages**, choose **Deploy from a branch**, then **main** and **/ (root)**, and press **Save**.

After a few minutes, check that `https://THEIR-USERNAME.github.io/adventurers-ledger/` loads. Later pushes to `main` update it.

### Claude artifact

1. Publish these files together as a **new** artifact in the user's account: `index.html`, `spells.json`, `spells-2024.json`, `spells-homebrew.json`, `items.json`, `items-2024.json`, `feats.json`, `creatures.json`, `guide.json`, `classes.json`, `classes-homebrew.json`, `pdf.min.js`, `pdf.worker.min.js`. Use the title "Adventurer's Ledger". Follow your artifact tool's own instructions.
2. Declare these capabilities on it:

   ```json
   {"db": {"rules": [
      {"path": "party", "read": "interact", "write": "owner"},
      {"path": "party/{self}", "read": "interact", "write": "interact"}
    ]}, "user": {}, "downloads": {}, "sample": {"images": true}}
   ```

   The rules are for the party view. They keep the shared cards to people invited to the page, even if the page is public. When updating an older copy, declare them **before** publishing the new `index.html`. Players outside the owner's organization must be invited as editors to share a character. Tell the user that editors can also change the page.

3. Have the user open it, name a character and look for "Saved to your account". Reload to confirm it's still there.

New artifacts are private. The user can share theirs from its page on claude.ai. For later changes, update the same artifact instead of making a new one, so saved characters stay with it.

If you have no tool that publishes several files, say so and offer one of the other two choices.

## Step 5: Items and feats (optional)

The spell, item and feat files already have the free rules content for 2014 and 2024 and short summaries of popular entries from other books. Everything else can be typed in by hand. Offer the user these choices:

- **Keep them as they are.**
- **Add their own homebrew**, which you convert to the format in `DATA.md`.

Don't copy paid book content into a public repo or page. After changing a file, check that it's valid JSON, reload the page and search for one of the entries.

## Step 6: Move existing characters (optional)

If the user already has characters in another copy of the ledger, each copy stores its own, so nothing moves by itself. For each character:

1. In the old copy, open the character and press **Export**. It downloads a `.json` file or copies the text.
2. In the new copy, press **Import** and follow what it shows.

Moving from localhost to the web counts as a new copy too.

## Step 7: Finish

Tell the user, briefly:

- Where the folder is, and their link if there is one.
- That they can now ask for changes in plain words, such as "make the theme dark blue" or "add a tab for pets". Open Claude in this folder so it reads `CLAUDE.md`.
- To press **Export** now and then. Clearing browser data deletes characters that are saved only in the browser.

When you change something, check it in the browser first. If they use GitHub, commit and push to their own `origin` once they're happy with it.

**Getting updates from the original (only if they ask):** commit their work, then run `git fetch upstream` and `git merge upstream/main`. Explain any conflict and let them choose. Their version wins unless they say otherwise.

## If something goes wrong

| Problem | Fix |
|---|---|
| "The spell list didn't load" | The page was opened from disk, or a data file is missing or isn't valid JSON. |
| Pickers show 0 results | The data files are still empty. See step 5. |
| Characters are missing | They're in another browser, or at another address or port. Open the old one and use Export. |
| "Claude isn't available here" | Normal outside a Claude artifact. Custom classes can be filled in by hand. |
| Export doesn't download a file | Outside a Claude artifact it copies the text instead. Paste it into a file ending in `.json`. |
| GitHub Pages shows 404 | Wait a few minutes, then check that Pages uses `main` and `/ (root)`. |

## If you can't run commands

Guide the user by hand:

1. Fork the repo at https://github.com/Jiggle-89/adventurers-ledger/fork (they need a free GitHub account).
2. Turn on GitHub Pages in the browser as described in step 4, after telling them it will be public.
3. Check their link together using the checks in step 3.
4. For changes, they can edit files on github.com with the pencil button, but Claude Code is much easier for this.
