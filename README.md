# 🏎️ City Rush

A fast, pixel-styled 2D top-down car racing game that runs in the browser. Dodge traffic, collect coins, use nitro and survive 10 levels that get harder every time, across a changing Day, Evening and Night city.

**Platform:** Browser · **Stack:** HTML, CSS, JavaScript · **Dependencies:** None

## 🎮 Play

**Live demo:** `<add your hosted link here>`

Or run it locally: download `index.html` and open it in any modern browser. No install or build step is needed.

## ✨ Features

- **10 levels** with rising speed, longer tracks and denser traffic
- **Smart traffic:** from level 3, cars signal and change lanes; from level 6, oil slicks appear on the road
- **Day, Evening and Night modes** that change automatically every 30 seconds with a smooth fade, or can be locked manually
- **Realistic city look:** asphalt texture, crosswalks, trees, rooftops, shadows, glowing headlights, streetlights and lit windows at night
- **Different vehicles:** sedans, vans and sports cars in natural paint colors
- **Nitro boost** with flame sparks and speed lines, refilled by fuel pickups
- **3 lives per level**, with crash sparks and brief invincibility after a hit
- **Sound effects:** synthesized engine hum that rises with speed, plus coin, fuel, crash, oil-slick, lane-change, click and win/lose sounds, all generated in the browser with no audio files
- **Pixel-art UI** using the Press Start 2P and VT323 fonts
- **Progress saving:** unlocked levels are stored in your browser
- **Mobile friendly** with on-screen buttons and tap-to-steer

## 🕹️ Controls

| Action | Keyboard | Touch |
|---|---|---|
| Steer left / right | `←` `→` or `A` `D` | Tap the left or right side of the road, or use the ◀ ▶ buttons |
| Nitro | `Space` or `↑` | Hold the **Nitro** button |
| Pause | `P` or `Esc` | **Pause** button |
| Mute / unmute | `M` | Speaker button |

The game also pauses on its own when you switch tabs.

## 🎯 How to play

1. Pick a level from the menu. Only unlocked levels are available.
2. Switch lanes to avoid cars and oil slicks.
3. Grab gold coins for points and fuel cans to refill nitro.
4. Reach the checkered finish line before you lose all 3 lives.
5. Clear a level to unlock the next one.

## 🌗 Time of day

Use the buttons under the road:

- **Auto:** cycles Day → Evening → Night
- **Day / Evening / Night:** locks that mode

## 🛠️ Tech stack

- HTML5 Canvas for rendering
- Vanilla JavaScript (no frameworks or libraries)
- CSS for the UI
- Web Audio API for sound effects
- Google Fonts (Press Start 2P, VT323)

The whole game is a single file, which makes it easy to host on GitHub Pages, Netlify or Vercel.

## 🚀 Deploy to GitHub Pages

1. Rename the game file to `index.html` and push it to a repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`.
4. Save. Your game will be live at `https://<your-username>.github.io/<repo-name>/`.

## 🗺️ Roadmap

- [ ] Background music
- [ ] Car garage with unlockable cars
- [ ] Weather (rain, fog)
- [ ] Boss levels
- [ ] Online leaderboard
- [ ] TypeScript and Vite version

## 📄 License

Released under the [MIT License](LICENSE). Feel free to fork and build on it.

## 👤 Author

**`<Your Name>`**
GitHub: [`@your-username`](https://github.com/your-username) · LinkedIn: [`your-profile`](https://linkedin.com/in/your-profile)

If you enjoyed the game, give the repo a ⭐
