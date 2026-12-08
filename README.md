# VEXORYN OS

**Beyond the browser.**

VEXORYN OS is an open-source, retro-futuristic desktop environment simulation built with HTML, CSS and JavaScript. It runs in a web browser without dependencies, a backend or a real operating system kernel.

## Getting started

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Launch Terminal and enter `help` to discover available commands.

## Features

- First-launch boot animation with reduced-motion support
- Desktop, start menu, taskbar and movable, minimizable and maximizable windows
- Interactive virtual terminal with command history
- Virtual files and folders stored in the browser
- Text/code editor with sandboxed HTML preview
- Configurable accent color and wallpaper
- Bundled optional notes and calculator apps
- Local recovery/reset controls

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Self-contained application, styles and JavaScript |
| `README.md` | Project documentation |
| `LICENSE` | MIT License |

## Contributing

Issues and pull requests are welcome. Explain the problem or feature, include reproduction steps for bugs, and test changes in a modern browser. Keep changes focused and avoid including credentials or personal information.

Before submitting a change, check that the desktop loads, windows open and close, the terminal responds to `help`, virtual files can be saved and reopened, and preferences survive a reload when browser storage is enabled.

## Limitations

This is a browser-based simulation, not a bootable operating system. Terminal commands operate on a virtual filesystem, not the host computer. Data is stored locally in the browser and can be lost when site data is cleared. Back up important files separately.

## Roadmap

- Automated browser tests
- Modular source code
- Improved keyboard navigation and accessibility
- Installable progressive web app (PWA)
- Expanded virtual applications and filesystem features

## License

Released under the [MIT License](LICENSE).
