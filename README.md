# Grayjay Jellyfin (template)

Experimental Grayjay source plugin for a self-hosted Jellyfin server.

## Important security note

This public repository contains **no Jellyfin password, access token, public IP, or private LAN address**.
Do not commit any Jellyfin access token or password to GitHub.

Grayjay's login flow captures the Jellyfin authentication header and stores the required authentication data locally in the app.

## Setup

This repository is a template. Before installing it, replace the placeholders in both files:

* `JELLYFIN\\\_HOST` → your Jellyfin host/IP, for example `192.168.1.50`
* `JELLYFIN\\\_PORT` → your Jellyfin port, for example `8096`

### JellyfinConfig.json

Replace every occurrence of:

* `JELLYFIN\\\_HOST`
* `JELLYFIN\\\_PORT`

### JellyfinScript.js

Replace:

`http://JELLYFIN\\\_HOST:JELLYFIN\\\_PORT`

with your Jellyfin URL, for example:

`http://192.168.1.50:8096`

## Install

Host the configured files somewhere Grayjay can reach, then install the URL to `JellyfinConfig.json`.

For this repository's GitHub Pages deployment the config URL is:

`https://asarandor101.github.io/Grayjay-Jellyfin/JellyfinConfig.json`

That URL only works as a usable Jellyfin source after the placeholders have been replaced for the intended server.

## Security recommendations

* Use a dedicated, non-admin Jellyfin user for Grayjay.
* Do not put Jellyfin passwords or access tokens in this repository.
* Keep a local Jellyfin server on a trusted LAN/VPN.
* Do not expose Jellyfin directly to the internet just to use this plugin.



## IF you are Stupid like me just put the zip file in ChatGPT and ask how to use it or do it for you.

## This hole Thing was built with it anyways :)

