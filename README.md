# DS Visualizer

Explore data structures in C through seven interactive chapters in French. Step through a C operation and watch the code, pointers, memory, and output change together. You can also open the matching course handout or work through a guided exercise.

![Chapter 2 shows a circular linked list beside the C source and the variable watch panel](docs/screenshots/circular-linked-list.webp)

[View the chapter selection screen](docs/screenshots/chapter-menu.webp).

## Run locally

Use Node.js 22 (22.12+) or Node.js 24 and npm. From the repository root:

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite. The [French classroom guide](GUIDE_UTILISATION.md) covers the first run, the player, and the exercise sheets.

For an offline copy, run `npm run build` and open `dist/index.html` directly in your browser. Keep the `cours/` and `exercices/` folders next to the HTML if you want the PDFs. The app uses hash routes so the chapter menu and player work from the local file. See the [deployment guide](DEPLOY.md) for hosting options.

## Chapters

| # | Topic | What to try |
|---|---|---|
| 1 | Piles et files statiques | Compare a stack with linear, shifting, and circular queues. |
| 2 | Listes simplement chaînées | Follow pointer changes in integer, circular, and student lists. |
| 3 | Piles et files dynamiques | Watch a linked queue update its head and tail as nodes leave. |
| 4 | Listes doublement chaînées | Step through a reversal and see both link directions change. |
| 5 | Listes doublement chaînées circulaires | Follow a full traversal or delete the head of a ring. |
| 6 | Arbres binaires | Compare recursive traversals and inspect the call stack. |
| 7 | Arbres binaires de recherche | Follow the comparisons and pointer updates during insertion, search, and deletion. |

In a chapter, choose **Scénarios** for a worked example or select an operation and press **Exécuter**. Use **← / →** to step, **Space** to play or pause, and **Échap** to return to the menu. **Exercices** opens the practice sheets from the main menu.

## Presa Android

From the main menu, open **Presa** to see pairing instructions and find the APK. Presa turns an Android phone into a Bluetooth presentation remote. The settings screen below shows the language, keyboard shortcuts, and timer preferences.

<img src="src/assets/presa/settings.jpg" width="235" alt="Presa Android settings with language, control shortcuts, and timer options">

## Development

```bash
npm test
npm run lint
npm run build
```

The [architecture and chapter reference](docs/VISUALIZER_INTERNALS.md) documents the plugin registry, playback engine, memory models, renderer, and invariants. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

The original DS Visualizer source code is available under the [MIT License](LICENSE). Bundled course and exercise materials, Presa assets, and other third-party content are subject to their respective terms.
