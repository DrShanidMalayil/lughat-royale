# Lughat Royale V5 - Flight Edition 🚁

A 3D battle royale vocabulary learning game built with Three.js featuring vehicles, helicopters, and Arabic-English vocabulary matching.

## 🎮 Game Features

- **Open World**: Explore a massive procedurally-generated terrain with mountains, water, and highways
- **Multiple Vehicles**: Drive cars, bikes, boats, and fly helicopters!
- **Educational**: Match Arabic and English vocabulary words
- **First-Person Controls**: Mouse and keyboard controls with pointer lock
- **Dynamic Enemies**: AI-controlled enemies that can drive vehicles

## 🎯 How to Play

1. Click "DEPLOY" to start the game
2. Use WASD to move around
3. Press F to enter/exit vehicles
4. Click to capture enemies
5. Match Arabic words with their English translations to score points!

### Controls

- **[W,A,S,D]**: Move / Drive
- **[MOUSE]**: Aim / Steer
- **[F]**: Enter / Exit Vehicle
- **[SPACE]**: Jump / Fly Up (in helicopter)
- **[SHIFT]**: Fly Down (in helicopter)
- **[CLICK]**: Shoot/Capture

## 🚀 Deployment Options

### Option 1: Simple File Server (Recommended)

The easiest way to run the game locally:

#### Python 3:
```bash
cd lughat-royale
python3 -m http.server 8000
```

#### Python 2:
```bash
cd lughat-royale
python -m SimpleHTTPServer 8000
```

#### Node.js (using npx):
```bash
cd lughat-royale
npx http-server -p 8000
```

Then open your browser to: **http://localhost:8000**

### Option 2: Deploy to GitHub Pages

1. Create a new GitHub repository
2. Push this code to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/lughat-royale.git
   git push -u origin main
   ```
3. Go to repository Settings → Pages
4. Select "main" branch and "/" (root) folder
5. Click Save
6. Your game will be live at: `https://yourusername.github.io/lughat-royale/`

### Option 3: Deploy to Netlify

1. Go to [netlify.com](https://www.netlify.com/)
2. Drag and drop the `lughat-royale` folder
3. Your game will be instantly deployed!

### Option 4: Deploy to Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run in the project folder:
   ```bash
   cd lughat-royale
   vercel
   ```
3. Follow the prompts

### Option 5: Just Open the File

**Note**: This may not work in all browsers due to CORS restrictions with ES modules.

Simply double-click `index.html` or open it in your browser. If you see a blank screen, use one of the server methods above.

## 🛠️ Technical Details

- **Engine**: Three.js (WebGL)
- **Controls**: PointerLockControls
- **Terrain**: Procedurally generated using SimplexNoise
- **No Build Required**: Pure HTML/JavaScript - runs directly in the browser!

## 📦 File Structure

```
lughat-royale/
├── index.html          # Main game file (everything in one!)
└── README.md          # This file
```

## 🌐 Browser Requirements

- Modern browser with WebGL support (Chrome, Firefox, Edge, Safari)
- JavaScript enabled
- Mouse and keyboard

## 🎓 Vocabulary List

The game includes 15 Arabic-English word pairs:
- سيارة (Car)
- بندقية (Gun)
- خوذة (Helmet)
- منزل (Home)
- ماء (Water)
- حقيبة (Backpack)
- جسر (Bridge)
- طائرة (Plane)
- دواء (Medicine)
- عدو (Enemy)
- دراجة (Bike)
- قارب (Boat)
- مروحية (Helicopter)
- طريق (Road)
- جبل (Mountain)

## 🐛 Troubleshooting

**Game won't load?**
- Make sure you're running a local server (don't just open the HTML file)
- Check browser console for errors
- Ensure you have a stable internet connection (for Three.js CDN)

**Performance issues?**
- Close other browser tabs
- Try a different browser (Chrome usually performs best)
- Check if your GPU is being used (WebGL requires hardware acceleration)

**Controls not working?**
- Click "DEPLOY" and click in the game window to activate pointer lock
- Press ESC to exit pointer lock mode

## 📝 Credits

Game generated with assistance from Google's Gemini AI.

## 📄 License

Free to use and modify for educational purposes.

---

Enjoy the game! 🎮✨
