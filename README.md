<div align="center">
  <img src="docs/banner.png" alt="AniHub - Watch. Track. Make it yours." width="100%" />

  <br />

  <!-- Real, live counters from GitHub Releases -->
  <a href="https://github.com/Godzilla679/AniHub/releases">
    <img src="https://img.shields.io/github/downloads/Godzilla679/AniHub/total?style=for-the-badge&logo=github&label=TOTAL%20DOWNLOADS&labelColor=1b1030&color=ff4d94" alt="Total downloads" />
  </a>
  <a href="https://github.com/Godzilla679/AniHub/releases/latest">
    <img src="https://img.shields.io/github/downloads/Godzilla679/AniHub/latest/total?style=for-the-badge&label=LATEST%20RELEASE&labelColor=1b1030&color=7c4dff" alt="Latest release downloads" />
  </a>

  <br /><br />

  [![Latest Release](https://img.shields.io/github/v/release/Godzilla679/AniHub?style=flat&color=ff4d94)](https://github.com/Godzilla679/AniHub/releases/latest)
  [![Stars](https://img.shields.io/github/stars/Godzilla679/AniHub?style=flat&color=ffd54f)](https://github.com/Godzilla679/AniHub/stargazers)
  [![Discord](https://img.shields.io/badge/Community-Discord-5865F2?style=flat&logo=discord&logoColor=white)](https://discord.gg/Cvs4Svcqs7)
  ![Android](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=flat&logo=android&logoColor=white)

  <p>
    <b>AniHub</b> is a modern Android anime app with a glassy, fully themeable interface.
    Catch every new episode, stream in your favourite quality, keep your list in sync with AniList and MyAnimeList,
    download episodes for offline viewing, and change the whole look of the app to match your taste.
  </p>
</div>

---

## ✨ Features

### 🏠 **Home**
*   **Featured Carousel**: Big swipeable banners with one-tap *Watch* and *Details*.
*   **Continue Watching**: Jump straight back to the episode you stopped at.
*   **New Episodes**: The complete *Latest Episode* feed from AniKoto, page after page, with real episode numbers.
*   **Trending & Top Rated**: Poster rails powered by AniList and MyAnimeList.

### 🔍 **Search, Schedule & Details**
*   **Smart Search + Sort & Filter**: Find any series or movie fast. Genres, themes and demographics use MyAnimeList's official lists, and AniList tags can be combined on top.
*   **Airing Schedule**: See what airs each day of the week.
*   **Rich Detail Page**: Synopsis, genres, studio, score, and the full episode list (list or grid view).
*   **Sub / Dub Switch**: Pick your audio per episode.

### ▶️ **Player* 
*   **Quality Selector**: Auto or pick the resolution you want.
*   **Subtitles**: Choose language, size, colours, bold / italic, shadow, background and position.
*   **Playback Speed** and **Auto-Next** to keep binge sessions going.
*   **Watch Progress**: Episodes you've seen are remembered and shown in Continue Watching.

### 📥 **Offline**
*   **Download Episodes**: Save episodes (HLS) and watch without internet.
*   **Download Manager**: Choose where files are stored, resume downloads, clear the stream cache.

### 📚 **My List**
*   **Bookmarks**: Save anything to your list with one tap.
*   **AniList / MyAnimeList Sync**: Import, export and sync your lists.
*   **Google Sign-in**: Keep your profile and list tied to your account.

### 🎨 **Make It Yours**
*   **Two Complete Looks**: **Liquid Glass** (frosted, floating, glowing) or **Material** (solid, colourful tonal cards with an expanding navigation bar).
*   **10 Built-in Colour Themes**: Sakura, Cyber Rose, Peach Sunset, Cotton Candy, Emerald Forest, Ocean Deep, Crimson Ember, Golden Hour, Mocha & Cream, Lime Volt.
*   **Custom Themes**: Import a `.json` colour pack with **any number of colours** – they're spread across buttons, chips, headers and cards. Text switches between black and white automatically, so every background stays readable (even white).
*   **Fine-tuning**: Corner roundness, glass / surface strength, text size, background style (Glow / Flat / AMOLED black), multi-colour accents on/off.
*   **App or Device Font**: Use AniHub's own font or your phone's.

### 🔄 **Stay Updated**
*   **Built-in Auto-Updater**: New versions are fetched from GitHub Releases and installed in the app.

---

## 🖌️ Custom Theme Format

Only `colors` is required (any number, `#RGB`, `#RRGGBB` or `#AARRGGBB`).

```json
{
  "name": "Neon Nights",
  "colors": ["#FF4D94", "#7C4DFF", "#00E5FF", "#FFD54F", "#69F0AE"],
  "background": "#0B0614",
  "mode": "auto"
}
```

| Key | Required | What it does |
| --- | :---: | --- |
| `name` | – | Shown in Settings |
| `colors` | ✅ | The accent colours (any count) |
| `background` | – | Background colour; if missing it's picked from your colours |
| `text` | – | Text colour; used only if it's readable, otherwise black / white is chosen for you |
| `mode` | – | `auto`, `dark` or `light` |

Import it in **Settings → UI & Theme → Custom Themes → Import theme file**.

---

## 📱 Screenshots

<div align="center">
  <!-- Add your screenshots here -->
  <img src="docs/screenshots/home.png" alt="Home" width="220" />
  <img src="docs/screenshots/details.png" alt="Details" width="220" />
</div>

---

## 📥 Download

<div align="center">
  The latest signed APK is always on the Releases page.
  <br><br>
  <img src="https://img.shields.io/github/downloads/Godzilla679/AniHub/total?style=flat-square&label=Downloaded&color=ff4d94&suffix=%20times" alt="Downloads counter" />
  <br><br>
  <a href="https://github.com/Godzilla679/AniHub/releases/latest">
    <img src="https://img.shields.io/badge/Download_APK-ff4d94?style=for-the-badge&logo=android&logoColor=white" alt="Download APK" />
  </a>
</div>

**Requires Android 7.0 (API 24) or newer.** After the first install, AniHub updates itself.

---


---

## 💬 Community & Support

Need help, found a bug, or have an idea? Join the Discord.

<div align="center">
  <a href="https://discord.gg/Cvs4Svcqs7">
    <img src="https://img.shields.io/badge/Join_the_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
  </a>
</div>

---

> [!IMPORTANT]
> **Legal Disclaimer / DMCA:** AniHub does not host, store, upload, or distribute any media files on its servers. This project functions solely as a client interface that indexes and provides access to content from publicly available third-party sources.
> AniHub does not own or control any third-party content, and availability may vary depending on external providers.
> For copyright or legal concerns regarding specific media, please contact the respective hosting providers or rights holders directly.

---

<div align="center">
  <img src="docs/footer.png" alt="AniHub" width="640" />
  <br /><br />
  If AniHub made your watching better, please consider giving it a ⭐
  <br /><br />
  <sub>Hatsune Miku &copy; Crypton Future Media, INC. &mdash; <a href="https://piapro.net">www.piapro.net</a>. Character artwork used under the <a href="https://piapro.net/intl/en_for_creators.html">Piapro Character License</a>.</sub>
</div>

&copy; 2026 **AniHub**. All Rights Reserved.
