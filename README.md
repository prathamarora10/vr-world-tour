![VR World Tour](.github/banner.svg)

# 🌍 VR World Tour

**Four cities, 360° views, zero jet lag.**

<a href="https://prathamarora10.github.io/vr-world-tour/PRO-C158-Student-Activity/"><img src=".github/play.svg" alt="Open Demo" width="220"></a>

<img src=".github/screenshot.svg" alt="The four destinations in the lobby" width="640">

## 🎮 Controls

| Input | Action |
|---|---|
| 🎯 Aim at a city ring | Highlights the destination |
| 🖱️ Click | Drops you into a 360° view |
| 🚁 Click a helicopter | Flies you to another viewpoint |
| 🥽 VR button | Opens the scene in a headset |

## ⚡ Power-ups

- 🧊 **A-Frame** builds the 3D world in HTML
- 📸 **20 panoramas**, five for each city
- 🧩 **Custom components** handle the tour, the cursor and the side views

## 🚀 Insert coin

```bash
git clone https://github.com/prathamarora10/vr-world-tour.git
cd vr-world-tour/PRO-C158-Student-Activity
python3 -m http.server 8000   # then open http://localhost:8000
```

## 🗺️ Level map

```
js/Tour.js           🗺️ city cards and tour state
js/SideView.js       🚁 extra viewpoints
js/CursorEvents.js   🎯 hover and click logic
assets/360_images/   📸 the panoramas
```

---

🏅 Built in 2022 while I was learning to code. More projects on [my profile](https://github.com/prathamarora10).
