# EEG Brainwave Pattern Visualization

**Task 2 — Internship Project**

## What This Does
This is a fully standalone EEG brainwave visualization web application. It simulates and visualizes 5 EEG frequency bands with interactive charts and clinical interpretation.

## Features
- **Time Domain Chart** — Waveform plots of all 5 brainwave channels over selectable time windows
- **Frequency Spectrum (PSD)** — Power Spectral Density of each band
- **Band Power Comparison** — Bar chart comparing relative power across bands
- **Brainwave Interpretation** — Clinical descriptions & states for each band
- Channel selector & time-window controls

## Brainwave Bands Covered
| Band   | Frequency     | Associated State          |
|--------|---------------|---------------------------|
| Delta  | 0.5–4 Hz      | Deep sleep / healing       |
| Theta  | 4–8 Hz        | Drowsy / meditative        |
| Alpha  | 8–13 Hz       | Relaxed / awake            |
| Beta   | 13–30 Hz      | Active / focused           |
| Gamma  | 30–100 Hz     | Cognitive peak             |

## How to Run
1. Open `index.html` in any modern web browser (Chrome, Firefox, Edge, Safari)
2. No server or installation required — it's fully self-contained HTML

## Project Structure
```
eeg_project/
├── index.html    ← Main application (open this)
└── README.md     ← This file
```

## Deliverables Completed
- [x] Brainwave pattern plots (Time domain, PSD, Band power)
- [x] Charts for all 5 EEG bands
- [x] Interpretation of each brainwave state
