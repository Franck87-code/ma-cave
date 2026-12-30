# Ma Cave

Offline-first wine cellar manager, a single-page web app (PWA). Interface in French.
Gestion de cave à vin hors ligne, installable sur l'écran d'accueil Android.

**App / Appli : https://franck87-code.github.io/ma-cave/**

## Features / Fonctions

- Configurable cellar: number of rows, bottles per row, fresh / temperate zones
  (default: 6 rows of a 2-zone wine fridge)
- Suggests a row for each new bottle, tracks the drink-by window
- Label reading from a photo with Gemini (free key) or Claude (API key)
- Photos taken without network are queued, then analysed when you decide
- JSON backup and restore, to move data between phone and PC
- Works offline once installed

## Install on Android / Installer sur Android

1. Open the link above in Chrome, Brave or Opera.
2. Browser menu → "Add to Home screen" / « Ajouter à l'écran d'accueil ».

## Privacy / Données personnelles

Your wines and photos stay in your browser (local storage on your device).
They are never sent to this repository.
API keys are stored only in your browser. Photos are sent to Google or Anthropic
only when you ask for a label reading.
Each browser keeps its own data and keys: use the JSON export to move them.

Vos vins et photos restent dans votre navigateur. Les clés API aussi, une par navigateur.
Utilisez l'export JSON pour les déplacer.
