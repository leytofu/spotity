# SPICETIFY SETUP GUIDE by leyyyy

## 0. Get the files

Skip if you already have this folder. Pick either way.

**With Git** — install Git, open PowerShell/Terminal, and run:

```sh
git clone https://github.com/leytofu/spotity.git
```

**Without Git (ZIP)** — open https://github.com/leytofu/spotity in a browser, click the green **<> Code** button, then **Download ZIP**. Right-click the ZIP → **Extract All** (Windows) or double-click it (macOS), and open the extracted `spotity-main` folder.

Either way is the "spotity" folder used below — the Spotify installer is inside.

## 1. Install Spotify

- Windows: run the Spotify installer in this folder (`spotify-1-2-17-834.exe`).
- Already have Spotify? Uninstall it, then install the new one.
- Open Spotify once, log in, and wait ~1 minute so it creates its files. Then close it completely.

## 2. Install Spicetify

**Windows**

1. Press Win (⊞), type "PowerShell", open it.
2. Paste this line and press Enter:

```powershell
iwr -useb https://raw.githubusercontent.com/spicetify/cli/main/install.ps1 | iex
```

**macOS / Linux**

1. Open Terminal.
2. Paste this line and press Enter:

```sh
curl -fsSL https://raw.githubusercontent.com/spicetify/cli/main/install.sh | sh
```

The installer also asks if you want Spicetify Marketplace (browse themes/extensions inside Spotify). Answer **Yes**.

## 3. Apply it

Close Spotify, then open.

## 4. Install the plugins

Look at the top-left of Spotify: click the basket (Marketplace) icon, search each name below, and press **Install**.

**Extensions**

- Auto Skip Videos
- adblockify

**Theme**

- Hazy

**Snippets**

- Disable Homepage Recommendations
- Hide made by for you
- Remove Popular sections from homepage

## 5. Finish

Close Spotify and open it again so the theme and add-ons load.

## Tips

- Copy-paste the whole line (para dali). Don't retype it.
- Run PowerShell normally — not as Administrator.
- Keep Spotify closed while a command runs.

---

by: leycute :)
