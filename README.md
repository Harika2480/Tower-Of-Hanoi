# 🗼 Tower of Hanoi

An interactive **Tower of Hanoi** puzzle game built with **HTML**, **CSS**, and **JavaScript (jQuery)**. Solve the classic mathematical puzzle by moving disks between pegs, following the rules!

---

## 🎮 Live Demo

> Open `Tower Of Hanoi/index.html` in your browser to play locally.

---

## 📸 Preview

![Tower of Hanoi Game](https://upload.wikimedia.org/wikipedia/commons/0/07/Tower_of_Hanoi.jpeg)

---

## 📖 About the Game

The **Tower of Hanoi** is a classic mathematical puzzle consisting of three rods and a number of disks of different sizes. The objective is to move the entire stack of disks from the first rod to another rod, following these rules:

1. ✅ Only **one disk** can be moved at a time.
2. ✅ Each move consists of taking the **uppermost disk** from one rod and placing it on top of another rod.
3. ❌ **No disk may be placed on top of a smaller disk.**

The minimum number of moves required to solve the puzzle with **n** disks is **2ⁿ − 1**.

---

## 🚀 Features

- 🎯 **Interactive Gameplay** – Click to select and move disks between pegs
- 🔢 **Move Counter** – Tracks the number of moves made
- 🏆 **Win Detection** – Detects when the puzzle is solved and shows your score vs. the perfect score
- 📏 **Adjustable Difficulty** – Choose the tower height (3 to 15 disks)
- ✨ **Hover Effects** – Visual feedback on hovering over rings
- 🔴 **Illegal Move Indicator** – Animated "rumble" effect when an invalid move is attempted
- 🔄 **Reset / Restart** – Start a fresh game at any time

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| HTML5 | Page structure and layout |
| CSS3 | Styling, animations, and responsiveness |
| JavaScript (ES5) | Game logic and interactivity |
| jQuery 3.1.0 | DOM manipulation and event handling |
| Google Fonts (Press Start 2P) | Retro pixel-art typography |

---

## 📂 Project Structure

```
Tower-Of-Hanoi/
│
├── Tower Of Hanoi/
│   ├── index.html        # Main HTML file (entry point)
│   ├── main.js           # Game logic (JavaScript)
│   └── css/
│       ├── style.css     # Main styles and animations
│       └── normalize.css # CSS reset for cross-browser consistency
│
└── README.md             # Project documentation
```

---

## ▶️ How to Play

1. **Clone or download** this repository.
2. Open `Tower Of Hanoi/index.html` in any modern web browser.
3. Click **"PICK LVL"** to select the number of disks (3–15).
4. Click **"START"** to begin the game.
5. **Click a peg** to pick up the top disk, then **click another peg** to place it.
6. Move all disks to either of the other two pegs to **win**!

---

## 🧮 Algorithm

The minimum number of moves to solve Tower of Hanoi with `n` disks:

```
Minimum Moves = 2^n - 1
```

| Disks | Minimum Moves |
|-------|--------------|
| 3     | 7            |
| 4     | 15           |
| 5     | 31           |
| 6     | 63           |
| 7     | 127          |

---

## 🖥️ How to Run Locally

```bash
# Clone the repository
git clone https://github.com/Harika2480/Tower-Of-Hanoi.git

# Navigate into the project folder
cd Tower-Of-Hanoi

# Open the game in your browser
start "Tower Of Hanoi/index.html"   # Windows
open "Tower Of Hanoi/index.html"    # macOS
xdg-open "Tower Of Hanoi/index.html" # Linux
```

> No installation or build step required — it runs directly in the browser!

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

- 🐛 Report bugs via [Issues](https://github.com/Harika2480/Tower-Of-Hanoi/issues)
- 💡 Suggest features or improvements
- 🔧 Submit a Pull Request

---

## 📝 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 👩‍💻 Author

**Harika**  
GitHub: [@Harika2480](https://github.com/Harika2480)

---

⭐ **If you enjoyed this project, please give it a star!** ⭐
