# SeCase Mods

A website to show, download and install Sepp's Minecraft mods.
Made to host on GitHub Pages and edit in VS Code.

## What's inside
- `index.html` : the whole website (1 file).
- the mod files (`.jar` and the CurseForge `.zip`) sit next to it.

## Put it online (GitHub Pages)
1. The repo is `TrackPixel/secase-mods`.
2. Make sure `index.html` and all the mod files are in the repo.
3. On GitHub: **Settings -> Pages -> Branch: main / root -> Save**.
4. After a minute the site is live at `https://trackpixel.github.io/secase-mods/`.

## How it works
- **Log in**: name + your own pin. Everything stays in the browser of that computer.
- **Admin**: log in with a name starting with `seppgielen` to see the player count.
- **Play**: downloads the mod and shows how to install it. You choose **ZIP** (CurseForge import) or **JAR** (mods folder).
- **Upload**: you must be logged in. Drag your own `.jar`/`.zip`; only you see it in your browser. To publish it for everyone, add the file to the repo and add a line to `MODS` in `index.html`.

## Add a mod for everyone
1. Put the file in the repo (next to `index.html`).
2. Open `index.html`, find `const MODS = [` and add a line:
   ```js
   {id:"mymod", name:"My Mod", mc:"1.21.1",
    info:"What the mod does.", file:"mymod-1.0.0.jar", zip:"MyMod-1.0.0.zip", fabric:true},
   ```

## Not possible yet (and why)
- **The site can't put the mod in your Minecraft folder** by itself. A browser isn't allowed to touch your `.minecraft` folder. So: download + install via CurseForge or the mods folder.
- **Real money** (a money pot) can't run on a free GitHub site. That needs a payment provider (Stripe) + a server + a grown-up's account. Coming later.
- **Other people's mods** (Sodium, JEI) are linked to CurseForge, not hosted here.
