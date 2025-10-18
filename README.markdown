# 2048 Game with Image Tiles

A custom implementation of the classic 2048 puzzle game, where tiles display images instead of numbers. Built using HTML, JavaScript, and Canvas, this game supports both keyboard and touch controls for desktop and mobile play.

## Features
- 4x4 grid with sliding and merging tiles.
- Tiles display unique images for each value (2, 4, 8, ..., 2048).
- Responsive design with swipe gestures for mobile devices.
- Score tracking and game-over detection.
- Restart functionality via tap (mobile) or Enter key (desktop).
- Fallback to numeric values if images fail to load.

## Demo
Try the game by opening `index.html` in a web browser. Swipe on mobile or use arrow keys on desktop to play.

## Setup
1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd 2048-image-tiles
   ```
2. **Run Locally**:
   - Open `index.html` in a modern web browser (Chrome, Firefox, Safari, etc.).
   - No server is required for basic functionality, but for custom images, you may need a local server (see below).
3. **Optional: Serve Locally**:
   - If using custom images hosted locally, serve the project to avoid CORS issues:
     ```bash
     python -m http.server 8000
     ```
   - Access at `http://localhost:8000`.
4. **Dependencies**:
   - None! The game runs entirely in the browser with vanilla JavaScript.

## How to Play
- **Objective**: Combine tiles to create a tile with the value 2048.
- **Controls**:
  - **Desktop**: Use arrow keys (Up, Down, Left, Right) to slide tiles.
  - **Mobile**: Swipe up, down, left, or right on the canvas.
- **Gameplay**:
  - Tiles with the same image merge to form a new image (e.g., two "2" tiles merge to a "4" tile).
  - A new tile (2 or 4) appears after each move.
  - The game ends when no moves are possible.
  - Restart by tapping (mobile) or pressing Enter (desktop).
- **Scoring**: Each merge adds the new tile’s value to your score.

## Customization
- **Change Images**:
  - Edit the `tileImages` object in `index.html` to map tile values to your own image URLs or local paths.
  - Example:
    ```javascript
    const tileImages = {
        2: 'images/cat.jpg',
        4: 'images/dog.jpg',
        // ...
    };
    ```
  - Ensure images are square (recommended: 90x90 pixels) to fit tiles properly.
- **Themes**:
  - Create themed sets (e.g., animals, emojis) by curating images for each tile value.
- **Enhancements**:
  - Add animations for tile movements (e.g., CSS transitions or canvas animations).
  - Modify colors in the `getTileColor` function for different backgrounds.
  - Adjust `tileSize` or `gridSize` for a different board layout.

## Repository Structure
```
2048-image-tiles/
├── index.html      # Main game file with HTML, CSS, and JavaScript
├── README.md       # This file
└── images/         # (Optional) Folder for local images
```

## Creating a GitHub Repository
1. **Initialize the Repository**:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: 2048 game with image tiles"
   ```
2. **Create a Repository on GitHub**:
   - Go to [GitHub](https://github.com) and sign in.
   - Click "New repository," name it (e.g., `2048-image-tiles`), and follow the prompts.
3. **Push to GitHub**:
   ```bash
   git remote add origin <repository-url>
   git branch -M main
   git push -u origin main
   ```
4. **Host with GitHub Pages** (optional):
   - Go to repository Settings > Pages.
   - Set the source to the `main` branch and root folder.
   - Access the game at `https://<username>.github.io/2048-image-tiles`.

## Contributing
- Fork the repository and submit pull requests for enhancements.
- Ideas for improvements:
  - Add animations for tile movements.
  - Implement a high-score system.
  - Support different grid sizes or themes.
- Report issues or suggest features via GitHub Issues.

## License
MIT License. Feel free to use, modify, and distribute this code.