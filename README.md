# SignBridge — AI Sign Language Learning Assistant

**Breaking Communication Barriers.**

SignBridge is an interactive web application built with **React + Vite**, **Tailwind CSS**, **MediaPipe Hand Landmarker**, and **TensorFlow.js** to help users learn **Indian Sign Language (ISL)** signs and practice hand gestures live using their webcam.

## Scope & Honest AI Design

- **Target Language**: Indian Sign Language (ISL), verified against ISLRTC references (not ASL equivalents—e.g., ISL *Sorry* uses the earlobe apology gesture; *Mother* anchors at the chin; *Father* anchors at the forehead).
- **Vocabulary Size**: **46 ISL signs** across 6 structured categories (**Basic Greetings**, **Common Words**, **Daily Communication**, **People & Relationships**, **Basic Expressions**, and **Numbers & Core**).
- **AI Recognition Support**: **14 static single-hand ISL gestures** (`Hello`, `Yes`, `No`, `Good`, `Bad`, `Food`, `Drink`, `Phone`, `Okay / Fine`, `One (1)`, `Two (2)`, `Three (3)`, `Four (4)`, `I Love You`) have labeled training data (`datasets/isl_landmarks_dataset.json`, 3,080 samples) and trained TensorFlow.js classifier outputs (`public/models/isl-classifier/`).
- **Unsupported Signs**: The remaining **32 signs** (two-handed, face-anchored, or motion-based) keep `recognitionSupported: false` and `modelLabel: null` in `src/data/islSigns.js`. Any gesture below confidence (`72%`) or margin (`18%`) thresholds displays **`Unknown Gesture`**.

## Key Features

1. **Sign Library** (`src/components/LearningModule.jsx`): 46 ISL sign cards with verified local SVG demonstrations (`public/signs/*.svg`), ISLRTC dictionary reference links, category filters, difficulty filters, search, alphabetical/AI-first sorting, learned progress tracking, and Practice launch.
2. **AI Recognition & Guided Practice Mode** (`src/components/RecognitionModule.jsx`): Live webcam + MediaPipe 21-point hand landmark overlay, TensorFlow.js classification, confidence bars, `Unknown Gesture` thresholding, Guided Practice sign selector, and an in-browser **Training Studio** for recording custom webcam samples.
3. **Quiz Mode** (`src/components/QuizModule.jsx`): 20-question ISL bank with randomized 10-question rounds, `Beginner` / `Intermediate` / `Advanced` difficulty filters, answer explanations, and `LocalStorage` progress history.

## Scripts

- `npm run dev` — Start local development server
- `npm run build` — Build production bundle (`dist/`)
- `npm test` — Run Vitest verification suite (`tests/signbridge.test.js`)
- `npm run train:model` — Regenerate `datasets/isl_landmarks_dataset.json` (3,080 samples across 14 classes) and retrain `public/models/isl-classifier/`
- `node scripts/generateSignAssets.mjs` — Regenerate SVG demonstration assets in `public/signs/`
