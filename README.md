# 🐍 SNAKE | Official Mobile Entertainment

A faithful, high-fidelity web recreation of the classic 1997 Nokia Snake game. This project brings the nostalgic "dot-matrix" aesthetic to modern browsers, featuring a fully playable game engine housed inside a retro 3310-inspired interface.

## ✨ Features

* **Authentic Retro UI**: Carefully crafted CSS recreating the iconic Nokia 3310 dark blue casing and green LCD screen.
* **Classic Gameplay Mechanics**:
  * Wrapping walls (moving off one edge brings you to the opposite side).
  * Progressive difficulty (speed increases every 50 points).
  * Self-collision detection.
* **Persistent High Scores**: Automatically saves your highest score using the browser's `localStorage`.
* **Responsive Controls**: Play seamlessly using a physical keyboard (Arrow keys) or the on-screen clickable keypad.
* **Visual Effects**: Includes an LCD grid overlay, blinking text, and CSS-based box-shadows to simulate device depth and screen glow.

## 🚀 Quick Start

This project is a completely standalone, zero-dependency single-file web application.

1. Download or clone the repository containing `Snake.html`.
2. Open `Snake.html` in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Click the **"INSERT COIN ↓"** button to smoothly scroll to the game console.
4. Press the **"MENU (START)"** button to begin!

## 🎮 Controls

| Action | Keyboard | On-Screen |
| :--- | :--- | :--- |
| **Start / Restart** | `Enter` or `Spacebar` | `MENU (START)` button |
| **Move Up** | `↑` (Arrow Up) | `↑` button |
| **Move Down** | `↓` (Arrow Down) | `↓` button |
| **Move Left** | `←` (Arrow Left) | `←` button |
| **Move Right** | `→` (Arrow Right) | `→` button |

## 🛠️ Technical Overview

* **Core Technologies**: HTML5, CSS3, Vanilla JavaScript.
* **Game Engine**: Custom game loop running at a variable tick rate, built on the HTML5 `<canvas>` API (rendering at a 300x240 resolution with a 12px scale block size).
* **Typography**: Uses the 'VT323' monospace font from Google Fonts to closely replicate the pixelated look of legacy mobile operating systems.
* **Architecture**: All logic, styling, and markup are contained within a single `Snake.html` file for ultimate portability.

## 📜 Credits

* Inspired by the original game created by **Taneli Armanto** in 1997 for Nokia devices.
