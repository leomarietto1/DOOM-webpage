# DOOM (1993) – Shareware Web Edition

A minimalist web wrapper to play the original 1993 **DOOM Shareware** (*Episode 1: Knee-Deep in the Dead*) directly in your browser using [js-dos](https://js-dos.com).

👉 **[PLAY NOW ONLINE](https://leomarietto1.github.io/DOOM-webpage/)**

---

## 🎮 Controls

| Key | Action |
| :--- | :--- |
| **Arrow Keys** | Move / Turn |
| **Ctrl** | Fire |
| **Space** | Open Doors / Use |
| **Alt + Left/Right** | Strafe |
| **Shift** | Run |
| **1 – 7** | Select Weapon |
| **Tab** | Toggle Automap |
| **Esc** | Game Menu |

---

## 💻 How to Run Locally
Because modern browsers block local `.jsdos` bundles when opened directly via `file://`, you need a local web server to run it offline:

1. Clone this repository or download the latest `.zip` from the [Releases](../../releases) page.
2. Open a terminal inside the project folder and start a local server:
   * **Python:**
     ```bash
     python -m http.server 8000
     ```
   * **Node.js:**
     ```bash
     npx serve
     ```
   * **VS Code:** Open the folder and click **Go Live** (using the *Live Server* extension).
3. Open `http://localhost:8000` in your browser and click **PLAY**.

---

## ⚖️ Legal Notice
This repository only includes the **Shareware** version of DOOM (`DOOM1.WAD`), which was originally released by **id Software** for free distribution. No commercial or registered game assets are hosted here.
