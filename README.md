# Snake Game

A classic, browser-based Snake game built with vanilla HTML, CSS, and JavaScript. Guide your snake to eat food and grow longer while avoiding collisions with walls and yourself!

## 🎮 Project Overview

This is a fully functional Snake game implementation using modern web technologies. The game features smooth animations, responsive controls, and a sleek dark-themed interface. Perfect for learning game development concepts or simply enjoying the classic Snake gameplay.

## ✨ Features

- **Smooth Animations**: Powered by `requestAnimationFrame` for optimal performance across all browsers
- **Score Tracking**: Real-time score display as you consume food
- **Responsive Canvas**: Dynamically renders the game stage with proper scaling
- **Dark Theme UI**: Modern radial gradient background with clean typography
- **Keyboard Controls**: Simple and intuitive arrow key controls
- **Collision Detection**: Detects wall collisions and self-collisions to end the game
- **Random Food Generation**: Food appears at random positions across the game board
- **Cross-Browser Compatible**: Polyfills included for older browsers via Modernizr

## 🕹️ How to Play

1. **Open the Game**: Simply open `index.html` in your web browser
2. **Control the Snake**: Use the **Arrow Keys** to move the snake:
   - ⬆️ Up
   - ⬇️ Down
   - ⬅️ Left
   - ➡️ Right
3. **Eat Food**: Guide your snake to the food tiles to grow longer and increase your score
4. **Avoid Collisions**: 
   - Don't hit the walls at the edge of the game stage
   - Don't run into your own snake body
5. **Game Over**: The game ends when you collide with a wall or yourself
6. **Restart**: Refresh the page to play again

## 🏗️ Tech Stack

- **HTML5**: Semantic markup and game canvas structure
- **CSS3**: Styling with modern features (flexbox, gradients)
- **JavaScript (Vanilla)**: Core game logic and physics
- **Modernizr**: Browser compatibility and polyfills

## 📂 Project Structure

```
Snake/
├── index.html          # Main HTML file with game container
├── main.js             # Game logic, controls, and animation loop
├── style.css           # Styling and layout
└── README.md          # This file
```

## 🚀 Installation & Usage

### Quick Start
1. Clone or download this repository
2. Navigate to the project folder
3. Open `index.html` in your web browser
4. Start playing!

### No Dependencies Required
This project uses vanilla JavaScript with no external frameworks or build tools required. Just open and play!

## 🎯 Game Mechanics

### Snake Movement
- The snake continuously moves in the direction set by your last key press
- The snake cannot reverse into itself (moving left while going right is prevented)

### Food & Growth
- Food appears as a tile on the game board
- When your snake head touches the food, the snake grows by one segment
- Your score increases by 1 for each food consumed

### Collision System
- **Wall Collision**: Game ends if the snake's head touches the boundary
- **Self Collision**: Game ends if the snake's body collides with itself
- No wrapping around edges - hitting walls ends the game

## 🎨 Customization

### Modify Game Settings
Edit `main.js` to adjust:
- Game speed (animation frame rate)
- Game board size
- Snake and food colors
- Difficulty levels

### Customize Appearance
Edit `style.css` to change:
- Background colors and gradients
- Snake and food colors
- Canvas size
- Font styles and score display

## 👨‍💻 Code Architecture

The game is structured into several modules:

- **Polyfill Section**: Provides `requestAnimationFrame` support for older browsers
- **DOM Manipulation**: Helper functions for class management
- **Core Utilities**: Math helpers, configuration, and utility objects
- **Group System**: Collection management for game entities
- **Game Logic**: Snake physics, collision detection, and game state management

## 🐛 Browser Compatibility

| Browser | Support |
|---------|---------|
| Chrome  | ✅ Full |
| Firefox | ✅ Full |
| Safari  | ✅ Full |
| Edge    | ✅ Full |
| IE 11   | ✅ With Polyfills |

## 📝 Credits

- Original concept based on the classic Snake arcade game
- CSS styling inspired by modern game UI design

## 📄 License

This project is open source and available for educational and personal use.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for improvements, bug fixes, or new features!

---

**Enjoy the game! 🎮**
