# Grayjay Jellyfin v13 (Public Template)

Experimental Grayjay source plugin for a self-hosted Jellyfin server.

## Features

- Movies in Grayjay
- TV series shown once instead of every episode in the main feed
- Series open as episode playlists
- Jellyfin Collections / BoxSets open as movie playlists
- Search for movies, series and collections
- Thumbnails
- Playback and downloads through Grayjay
- Grayjay/Jellyfin login flow

## Privacy / security

This public template contains no private LAN IP address, Jellyfin password, access token, or API key.

**Never commit your Jellyfin password or access token to GitHub.**

## Setup for your own server

Before publishing/installing your own copy, replace these placeholders in both files:

- `JELLYFIN_HOST` — your Jellyfin hostname or local IP, e.g. `192.168.1.50`
- `JELLYFIN_PORT` — your Jellyfin port, e.g. `8096`

### JellyfinConfig.json

Replace every occurrence of:

- `JELLYFIN_HOST`
- `JELLYFIN_PORT`

### JellyfinScript.js

Replace:

`http://JELLYFIN_HOST:JELLYFIN_PORT`

with your own Jellyfin URL.

Example:

`http://192.168.1.50:8096`

## Hosting

Host the configured `JellyfinConfig.json`, `JellyfinScript.js` and `JellyfinIcon.png`
at a URL Grayjay can reach. GitHub Pages is one option.

The public template itself is intentionally not preconfigured for anyone's private server.

## Recommended Jellyfin account

Use a dedicated non-admin Jellyfin user with only the libraries and permissions you actually want available in Grayjay.
