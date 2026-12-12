![GitHub License](https://img.shields.io/github/license/Edirom/edirom-web-components)
[![pages-build-deployment](https://github.com/Edirom/edirom-web-components/actions/workflows/pages/pages-build-deployment/badge.svg)](https://github.com/Edirom/edirom-web-components/actions/workflows/pages/pages-build-deployment)
[![Contributor Covenant](https://img.shields.io/badge/Contributor%20Covenant-2.0-4baaaa.svg)](CODE_OF_CONDUCT.md)

# Edirom Web Components

This repository gives an overview of the web components developed for [Edirom Online](https://github.com/Edirom/Edirom-Online) and [Edirom Mobile](https://github.com/Edirom/edirom-mobile). They are step by step replacing the ExtJS parts of the [Edirom Online Frontend](https://github.com/Edirom/Edirom-Online-Frontend). Since they are independent modules, they can be (re-)used in other contexts and web applications as well.

The [demo pages](https://edirom.github.io/edirom-web-components/) show how the components look and how internal and external interaction works. In most demos, external interaction with a component is demonstrated by HTML forms.

## Overview

| Component | Purpose | Edirom Online | Edirom Mobile | Demo |
|---|---|---|---|---|
| [edirom-3d-viewer](https://github.com/Edirom/edirom-3d-viewer) | Renders 3D scenes (primarily X3D) using [X_ITE](https://create3000.github.io/x_ite/) | ✓ (3D view) | – | [demo](https://edirom.github.io/edirom-web-components/demos/edirom-3d-viewer.html) |
| [edirom-annotation-view](https://github.com/Edirom/edirom-annotation-view) | List of annotations and detail view of a single annotation with source previews | – | ✓ | – |
| [edirom-audio-player](https://github.com/Edirom/edirom-audio-player) | Audio player based on HTML5 audio | ✓ (audio view) | – | [demo](https://edirom.github.io/edirom-web-components/demos/edirom-audio-player.html) |
| [edirom-authentication](https://github.com/Edirom/edirom-authentication) | Handles authentication in the Edirom Online Frontend | – | – | – |
| [edirom-concordance-navigator](https://github.com/Edirom/edirom-concordance-navigator) | Navigation through concordances, i.e. corresponding passages across the sources of a work | ✓ (concordance navigator) | ✓ | – |
| [edirom-connected-workspace](https://github.com/Edirom/edirom-connected-workspace) | Connects several devices in a shared session via WebSocket | ✓ | ✓ | – |
| [edirom-controls](https://github.com/Edirom/edirom-controls) | Control bar and small control widgets (button, select, spin box, …) for views | – | ✓ | [demo](https://edirom.github.io/edirom-web-components/edirom-controls/demo/) |
| [edirom-core-web-components](https://github.com/Edirom/edirom-core-web-components) | Small core components used by other components, e.g. `<edirom-icon>` | ✓ | ✓ | – |
| [edirom-desktop](https://github.com/Edirom/edirom-desktop) | Desktop shell with top bar and task bar | ✓ (desktop) | – | [demo](https://edirom.github.io/edirom-web-components/edirom-desktop/demo/) |
| [edirom-image-viewer](https://github.com/Edirom/edirom-image-viewer) | Displays IIIF images using [OpenSeadragon](https://openseadragon.github.io) | in progress | ✓ | [demo](https://edirom.github.io/edirom-web-components/demos/edirom-image-viewer.html) |
| [edirom-keycloak-handler](https://github.com/Edirom/edirom-keycloak-handler) | Keycloak authentication (`<keycloak-handler>`) | ✓ (optional) | – | – |
| [edirom-navigator](https://github.com/Edirom/edirom-navigator) | Hierarchical navigation menu for browsing editions | ✓ (navigator) | ✓ | – |
| [edirom-qr-code-scanner](https://github.com/Edirom/edirom-qr-code-scanner) | Scans QR codes from a live camera feed | ✓ (via concordance navigator) | ✓ | – |
| [edirom-text-viewer](https://github.com/Edirom/edirom-text-viewer) | Displays HTML text content in a scrollable container | – | ✓ | – |
| [edirom-verovio-renderer](https://github.com/Edirom/edirom-verovio-renderer) | Renders MEI as SVG using [Verovio](https://www.verovio.org) | ✓ (Verovio rendering) | – | [demo](https://edirom.github.io/edirom-web-components/demos/edirom-verovio-renderer.html) |
| [edirom-video-player](https://github.com/Edirom/edirom-video-player) | Video player | – | – | [demo](https://edirom.github.io/edirom-web-components/demos/edirom-video-player.html) |
| [edirom-window](https://github.com/Edirom/edirom-window) | Creates and displays windows using the [WinBox library](https://nextapps-de.github.io/winbox/) | – | – | [navigation](https://edirom.github.io/edirom-web-components/demos/navigation/index.html), [sample actions](https://edirom.github.io/edirom-web-components/demos/windows-sample-actions.html) |

✓ = used, – = not used (yet).
Details on usage, attributes and events can be found in the README of each component's repository.

## How this repository works

Components that have a demo on this site are included as git submodules, because the demo pages load the components' JavaScript files from there. Components without a demo are only listed in the table above.

Some components bring their own demo in their repository (e.g. `demo/index.html` in [edirom-desktop](https://github.com/Edirom/edirom-desktop) and [edirom-controls](https://github.com/Edirom/edirom-controls)). Including them as submodules publishes these demos here as well.

The helper component [edirom-web-component-demo](https://github.com/Edirom/edirom-web-component-demo) is used to build several of the demo pages.

## Related repositories

- [edirom-ws-server](https://github.com/Edirom/edirom-ws-server): WebSocket relay server used by edirom-connected-workspace
