<div align="center">

# 🎉 Soc Ops

### _Break the ice, make connections, have fun!_

**A social bingo game that transforms awkward mixers into engaging conversations**

[🚀 Get Started](#-quick-start) • [🎮 How to Play](#-how-to-play) • [🎨 Customize](#-customization) • [🤝 Contribute](#-contributing)

---

</div>

## 🌟 What is Soc Ops?

**Soc Ops** (Social Operations) is an interactive bingo game designed for in-person events, team building, conferences, and social gatherings. Instead of numbers, each square contains a fun prompt like "has a pet" or "speaks more than 2 languages." Players mingle, find people who match the prompts, and compete to get 5 in a row!

### ✨ Why Use Soc Ops?

- 🗣️ **Spark Conversations** - Give people a reason to talk and connect
- 🎯 **Break the Ice** - Turn awkward silences into fun interactions
- 🏆 **Gamify Networking** - Make meeting new people feel like play
- 📱 **Mobile-First** - Optimized for phones, perfect for on-the-go mingling
- ⚡ **Zero Setup** - No accounts, no downloads, just start playing
- 🎨 **Fully Customizable** - Adapt questions for any event or audience

## 🎮 How to Play

1. **Start the Game** - Open the app and tap "Start Game"
2. **Read the Prompts** - Each square has a unique question or trait
3. **Find Matches** - Walk around and find people who match each prompt
4. **Mark Squares** - Tap a square when you find a match
5. **Get BINGO!** - Complete 5 in a row (horizontal, vertical, or diagonal) to win!

> 💡 **Pro Tip**: The center square is a FREE SPACE - it's already marked!

## 🚀 Quick Start

### Prerequisites

- [Node.js 22](https://nodejs.org/) or higher

### Run Locally

```bash
# Clone the repository
git clone https://github.com/YOUR-USERNAME/my-awesome-bingo.git
cd my-awesome-bingo

# Install dependencies
npm install

# Start the development server
npm run dev
```

The app will open in your browser at `http://localhost:5173` 🎊

### Build for Production

```bash
npm run build
```

The optimized build will be created in the `dist/` directory.

## 🎨 Customization

Make the game your own! Here's how:

### Edit Questions

Open `src/data/questions.ts` and modify the array with your custom prompts:

```typescript
export const questions: string[] = [
  "loves coffee ☕",
  "is a morning person 🌅",
  "plays video games 🎮",
  // Add your own!
];
```

### Customize Colors & Styling

The app uses **Tailwind CSS v4**. Update the theme in `src/index.css`:

```css
@theme {
  --color-accent: #your-color;
  --color-accent-light: #your-lighter-color;
}
```

### Change App Title

Edit `index.html` to update the page title and meta description:

```html
<title>Your Event Name - Social Bingo</title>
<meta name="description" content="Your custom description" />
```

## 🌐 Deployment

### GitHub Pages (Automatic)

This project is configured to deploy automatically to GitHub Pages:

1. Push to the `main` branch
2. GitHub Actions builds and deploys automatically
3. Your game is live at `https://YOUR-USERNAME.github.io/my-awesome-bingo/`

Make sure GitHub Pages is enabled in **Settings** → **Pages** → **Deploy from a branch** → **GitHub Actions**.

### Other Platforms

Deploy to Vercel, Netlify, or any static hosting:

```bash
npm run build
# Upload the dist/ folder
```

## 🛠️ Tech Stack

- ⚛️ **React 19** - Latest React with modern features
- 🎨 **Tailwind CSS v4** - Utility-first styling with CSS-first config
- ⚡ **Vite** - Lightning-fast build tool
- 📘 **TypeScript** - Type-safe development
- ✅ **Vitest** - Unit testing framework

## 🤝 Contributing

We'd love your help making Soc Ops better! Here are some ways to contribute:

- 🐛 **Report bugs** - Open an issue if something isn't working
- 💡 **Suggest features** - Have an idea? Let us know!
- 🎨 **Improve design** - Make it look even better
- 📝 **Add questions** - Share fun prompts for different contexts
- 🔧 **Submit PRs** - Fix bugs or add features

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

## 📚 Workshop & Learning

👉 **Workshop participants**: Check out the [Lab Guide](.lab/GUIDE.md) for a guided tutorial on customizing this game with VS Code Copilot agents!

This project is designed as a hands-on learning experience for:
- AI-assisted development workflows
- Modern React and TypeScript patterns
- Tailwind CSS v4 features
- Component-driven architecture

## 📄 License

MIT © Harald Kirschner

---

<div align="center">

**Made with ❤️ for bringing people together**

[⭐ Star this repo](https://github.com/YOUR-USERNAME/my-awesome-bingo) • [🐛 Report Issues](https://github.com/YOUR-USERNAME/my-awesome-bingo/issues) • [💬 Discussions](https://github.com/YOUR-USERNAME/my-awesome-bingo/discussions)

</div>
