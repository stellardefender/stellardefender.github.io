# Stellar Defender (HTML, CSS, JavaScript)

Stellar Defender is a single-file arcade space shooter built with HTML, CSS, and vanilla JavaScript. Pilot your ship through 20 sectors, collect power-ups, and stop alien formations before they cross the defense line. No frameworks, installation, or build tools are required.

**🎮 [View online — play Stellar Defender in your browser](https://stellardefender.github.io/)**

## 👾 Features

* **20-sector campaign:** Fight alien formations and face a flagship every fifth sector. Defeat the final flagship in sector 20 to save Earth.
* **Weapons and shields:** Collect **R** for rapid fire, **T** for triple shot, **S** for a shield recharge, or **+** for repairs. Shield capacity can reach 200%.
* **Checkpoints and high scores:** Continue from the start of the latest unlocked sector and track your personal best. Progress persists between visits when browser storage is available.
* **Responsive playfield:** The game fits the viewport without page scrolling. On short landscape screens, the HUD moves beside the arena to leave more room to play.
* **Pause and resume:** Pause manually or let the game pause when you switch tabs. Fullscreen mode is available in supported browsers.
* **Canvas graphics:** Vector ships, a scrolling starfield, and particle effects are drawn directly in the browser. Reduced-motion preferences limit particle effects and stop starfield scrolling.

## 🛸 Getting Started

### Play Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/stellardefender/stellardefender.github.io
   ```

2. Navigate to the project folder:

   ```bash
   cd stellardefender.github.io
   ```

3. Open `index.html` in a modern browser and select **New mission**.

No installation or local server is required.

### Controls

| Action | Keyboard | Mouse or touch |
| --- | --- | --- |
| Move | Arrow keys or WASD | Drag anywhere on the playfield |
| Fire | Hold Space | Press and hold on the playfield |
| Pause | P or Esc | Select **Pause** |
| Resume | P or Esc | Select **Resume flight** |

**Scoring tip:** Finish a sector with your shield at its current maximum to earn a bonus of `100 × sector number` points.

## Online Demo

Open the [online demo](https://stellardefender.github.io/) and select **New mission** to start playing. To host your own copy, deploy `index.html` to a static host such as GitHub Pages or Netlify. No build command is needed.

## 📁 Project Structure

```text
index.html    # Complete game: markup, styles, rendering, input, and game logic
README.md     # Setup instructions, controls, and gameplay overview
```

## 💻 Technologies Used

* **HTML5** — Canvas playfield and native dialog menus.
* **CSS3** — Responsive Grid layout, dynamic viewport sizing, and mobile safe-area support.
* **Vanilla JavaScript** — Fixed-step game simulation, collision detection, pointer and keyboard input, and rendering with `requestAnimationFrame`.
* **Web Storage API** — Local checkpoints and personal-best scores.

## 📄 License

Released under the MIT License.

## 🙏 Acknowledgments

Inspired by classic arcade shooters such as *Galaga* and *Space Invaders*.
