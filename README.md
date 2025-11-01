# JSON Formatter

A beautiful, modern web-based JSON formatter that supports both normal double quotes and escaped quotes.

## Features

- ✨ Format JSON with proper indentation
- 📦 Minify JSON (remove whitespace)
- 📋 Copy formatted output to clipboard
- 🔄 Supports normal and escaped quotes
- 🎨 Modern, responsive UI
- ⌨️ Keyboard shortcuts (Ctrl+Enter to format)

## Usage

Simply open `index.html` in your browser or visit the GitHub Pages URL.

Paste your JSON (with normal or escaped quotes) into the input field and click "Format" or press Ctrl+Enter.

## GitHub Pages Setup

This repository is already configured with GitHub Actions to automatically deploy to GitHub Pages.

### Initial Setup

1. **Create a GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/jsonformatter.git
   git push -u origin main
   ```

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click on **Settings**
   - Scroll down to **Pages** in the left sidebar
   - Under **Build and deployment**, select **Source**: `GitHub Actions`
   - The site will be automatically deployed using the workflow in `.github/workflows/deploy.yml`

3. **Access your site:**
   - Your site will be available at: `https://YOUR_USERNAME.github.io/jsonformatter`
   - It may take a few minutes for the first deployment to complete
   - Future pushes to the `main` branch will automatically trigger a new deployment

### Automatic Deployments

After the initial setup, any push to the `main` branch will automatically:
- Trigger the GitHub Actions workflow
- Build and deploy your site to GitHub Pages
- Make changes live within a few minutes

## Example JSON

Normal quotes:
```json
{"name": "John", "age": 30}
```

Escaped quotes:
```json
{"message": "He said \"Hello\""}
```

Both:
```json
{"name": "John", "message": "He said \"Hello\" and then left"}
```

## License

MIT License - feel free to use this project for any purpose.

