<p align="center">
  <img src="banner.jpg" alt="Prince of Persia: Warrior Within Randomizer" width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/download-v1.0-c4291e?style=for-the-badge" alt="Download v1.0"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2b2324?style=for-the-badge" alt="Windows 10 | 11">
  <img src="https://img.shields.io/badge/languages-8-2b2324?style=for-the-badge" alt="8 languages">
</p>

<h3 align="center">Every seed is a new game.</h3>

<p align="center">
  Enemies and their weapons, bosses in each other's arenas, swords, the Prince's health and sand powers,<br>
  traps, sand, music and sounds — all shuffled from one seed.<br>
  <b>Same seed + same settings = the same game</b>, so you can race your friends.
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> &nbsp;·&nbsp;
  <a href="#quick-start"><b>Quick start</b></a> &nbsp;·&nbsp;
  <a href="#what-gets-randomized"><b>Features</b></a> &nbsp;·&nbsp;
  <a href="#troubleshooting"><b>Help</b></a> &nbsp;·&nbsp;
  <a href="#українською"><b>Українською</b></a>
</p>

## What gets randomized

| | What changes |
|:--|:--|
| ⚔️&nbsp;**Enemies** | Enemy types, how many come in a wave, extra enemies (Imperial, Silhouettes, Crow Master) |
| 🗡️&nbsp;**Weapons** | Enemy weapons and weapon racks |
| 💀&nbsp;**Bosses** | Shahdee, Kaileena and the golems can end up in each other's arenas — the ship, 085, 065, 415, 215, 235, 205 and the final 710 |
| ❤️&nbsp;**Prince** | Starting health, sand powers, time portals, sword combos |
| ⚜️&nbsp;**Swords** | The story swords and the secondary weapon in the fortress |
| ⏳&nbsp;**World** | Trap damage, sand in containers (also shuffled across the whole world), vessels, save fountains / chests / weapon racks swap places |
| 🎵&nbsp;**Sounds** | Music, sound effects, voices |
| 🎲&nbsp;**Presets** | "Light", "Normal", "Chaos" — or your own. Share a preset + a seed and everyone plays the same game |

## Requirements

- **Your own copy of Prince of Persia: Warrior Within** for PC (Steam, GOG or Ubisoft). No game files are included — the randomizer only changes the copy of the game on your PC.
- **OpenJade 1.0.0** (or the 26.10 build) for all features. Without OpenJade, with the normal Steam / GOG game, you get enemies, their weapons, racks, sounds and the starting sand powers.
- **Windows 10 / 11, 64-bit.** Nothing to install: `Randomizer 1.0 + Python.zip` has its own Python. The smaller `Randomizer 1.0.zip` downloads Python by itself on the first start (~21 MB, once) if your PC has none. Windows 7 / 8.1: install Python 3.8 and use `Randomizer 1.0.zip`.
- About **3 GB of free disk space** while a build runs.

## Quick start

1. **Close the game.**
2. Download **`Randomizer 1.0 + Python.zip`** from [Releases](../../releases/latest) and unzip it into any folder — not into the game folder, and don't run it from inside the archive.
3. Double-click **`Randomizer.exe`**. If Windows says "Windows protected your PC", click *More info → Run anyway*.
4. Pick a preset — **Light**, **Normal** or **Chaos** — type any seed and press **Build**. The first build takes a few minutes.
5. Let it put the build into the game, press **Play** and start a **new game**.

To go back to the normal game, press **Restore the original**. Your original `prince.bf`, `openjade.exe` and `sound.big` are never changed. Full instructions are in `README_EN.txt` / `README_UA.txt` inside the archive.

## Troubleshooting

<details>
<summary><b>The window doesn't open / python.org opens</b></summary>

Python could not be downloaded (no internet or an old Windows). Use `Randomizer 1.0 + Python.zip`, or install Python 3.8+ with "Add python.exe to PATH" ticked. With the "+ Python" archive, check that the antivirus didn't take files from `files\python` (unzip it again).

</details>

<details>
<summary><b>"not the original prince.bf"</b></summary>

The game already has a randomized `prince.bf`. Put the original `prince.bf` (from a clean game) next to `Start_Randomizer.bat` and build again.

</details>

<details>
<summary><b>"openjade_rand.exe was NOT created"</b></summary>

This OpenJade version is not supported. The build is made, but bosses, swords, health and traps don't work without `openjade_rand.exe`.

</details>

<details>
<summary><b>The build is very slow or breaks off</b></summary>

An antivirus is scanning every new copy of the game — add the randomizer folder to its exclusions. Also check that there are ~3 GB free ("Clean up old builds…" frees space).

</details>

<details>
<summary><b>Anything else</b></summary>

Open an [issue](../../issues) and attach `files\last_build_log.txt` (the log of the last build) and your seed.

</details>

## Credits

Made by [V0v9](https://github.com/V0v9). Thanks to everyone who tests seeds and reports bugs.

A fan project, not affiliated with or endorsed by Ubisoft. Prince of Persia is a trademark of Ubisoft Entertainment. Use at your own risk; it's a good idea to back up your saves.

---

## Українською

**Рандомайзер Prince of Persia: Warrior Within 1.0.** Кожен seed — нова гра: вороги та їхня зброя, боси на чужих аренах, мечі, здоров'я і сили принца, пастки, пісок, музика і звуки. Той самий seed з тими самими налаштуваннями — та сама гра.

1. Закрий гру.
2. Завантаж **`Randomizer 1.0 + Python.zip`** з [Releases](../../releases/latest) і розпакуй у будь-яку папку (не в папку гри і не запускай з архіву).
3. Запусти **`Randomizer.exe`**. Windows пише "Windows захистив ваш ПК" — "Докладніше" → "Усе одно запустити".
4. Вибери набір (**Легкий**, **Звичайний**, **Хаос**), введи seed і натисни **"Зібрати"**.
5. Встав збірку в гру, натисни **"Грати"** і почни **нову гру**.

Потрібна своя копія гри (Steam, GOG, Ubisoft) — файлів гри тут немає. Для всіх можливостей — OpenJade 1.0.0. Python встановлювати не треба. "Повернути оригінал" повертає звичайну гру. Детально — у `README_UA.txt` в архіві.
