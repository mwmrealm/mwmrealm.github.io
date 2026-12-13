# Mohammed Waqas Madanoor — 3D Portfolio

A personalized version of the 3D Atrium portfolio. The original WebGL atrium, particle sculptures, project routes, and core interactions are retained.

## Run locally (Windows)

1. Extract the ZIP.
2. Open the extracted `3d-atrium-portfolio-template-main` folder in VS Code.
3. Open the integrated terminal in that folder.
4. Run:

   ```powershell
   python serve.py
   ```

5. Open `http://localhost:8779/` in Chrome or Edge.

Keep the terminal open while viewing the portfolio. Press `Ctrl+C` to stop the local server.

## Welcome screen and music

The first screen shows Mohammed's portrait as a hanging ID card. Select **ENTER PORTFOLIO** to reveal the original 3D portfolio. The same click is the browser-approved user interaction that starts background music.

To add music later, follow [PORTFOLIO-MUSIC.md](PORTFOLIO-MUSIC.md). The expected file name is `assets/portfolio-music.mp3`.

## Portfolio sections

- Work and About retain the original Atrium navigation and experience.
- More Projects lists additional projects with links to their GitHub repositories.
- Certificates opens the four supplied PDF certificates for viewing or download.
- Contact details use the Gmail address from the supplied CV, plus GitHub, LinkedIn, and the MapMinds live demo.

## Configuration

Personal content is stored in `portfolio.config.json`. The four 3D project slots are unchanged:

- `btq`
- `shield-tower`
- `bynar`
- `map`

After editing the configuration, apply it with:

```bash
node scripts/apply-config.mjs
```

## Certificates

The `certificates/` folder contains the four certificate PDFs supplied for this portfolio. The Certificates section links directly to those files.

## Original 3D assets

The original Atrium scene bundle and particle point data are retained. The project-specific project list and descriptions are personalized; the original 3D scene implementation has not been replaced.
