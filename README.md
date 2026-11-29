# PvU Plant Tracker extension

![Browser extension](https://img.shields.io/badge/Browser_extension-e16f24?style=flat-square)
![No longer maintained](https://img.shields.io/badge/No_longer_maintained-6e7781?style=flat-square)
![2021](https://img.shields.io/badge/2021-6e7781?style=flat-square)

A Chrome extension for Plant vs Undead players. It shows when your plants need water next, directly on the game's marketplace page.

> [!NOTE]
> This project is no longer maintained. It depends on the game's own web app and on a backend that is no longer guaranteed to run. The code stays here as a record of what it was and how it was built.

## What it does

- Watches the requests the marketplace page makes to the game's farm API.
- Adds a "Timers" box to a plant page with the water reset time and the minutes left.
- On a list of plants, adds one timer per plant and marks the ones that reset within 10 minutes.
- Sends the plant data it sees to a backend, which the Discord bot uses to send reset and harvest alerts.
- Keeps a short cache so the same request is not repeated.

## How it was built

| Layer | Choice |
| --- | --- |
| Platform | Chrome extension, Manifest V3 |
| Background | Service worker listening with `chrome.webRequest` |
| Page | Content script that builds the timer boxes with plain DOM code |
| Dependencies | None, no build step |

The service worker catches the page's own request to the farm API, repeats it with the same headers, and passes the result to the content script and to the backend. That way the extension needs no login of its own.

```
manifest.json   permissions and entry points
background.js   request sniffing, cache, backend calls
content.js      timer boxes injected in the page
popup.html      empty popup
```

## Run it locally

There is nothing to install or build.

1. Open `chrome://extensions` and turn on developer mode.
2. Choose "Load unpacked" and select this folder.
3. Open https://marketplace.plantvsundead.com and visit a plant.

The backend address is set in `background.js`. A commented localhost line is there for local testing.

## Related

Part of a small suite for the game:

- [pvu-plant-tracker-discordbot](https://github.com/jonathanfernandezfm/pvu-plant-tracker-discordbot), the bot that sends the alerts.

A third part, the backend that stores the plant data, exists as a private repository.
