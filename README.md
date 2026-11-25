# SPICETIFY SETUP GUIDE by leyyyy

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

Close Spotify, open a **new** PowerShell/Terminal window, then run:

```sh
spicetify backup apply
```

Open Spotify again — it should be patched.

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
- Keep Spotify closed while a `spicetify` command runs.

---

by: leycute :)
