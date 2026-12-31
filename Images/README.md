# AzuMC Shared Image Library

Version: 1.0.0

This folder is the shared image source for the AzuMC website.

## Assets

- `branding/azu-logo-lockup.png` — website hero logo
- `branding/favicon.svg` — website favicon
- `addons/azu-essential.png` — AZU Essential catalog thumbnail

## Usage

Use the raw GitHub URLs from the `main` branch:

`https://raw.githubusercontent.com/VathanaCoder/AzuMC-Mods/main/Images/...`

Append a version query such as `?v=1.0.0` when referencing an asset to control browser caching.

## Updating

When replacing or adding images:
1. Keep the folder structure organized.
2. Update this manifest and increment the image-library version.
3. Update the matching website image URL version query (for example, `?v=1.0.1`) when an existing image changes.

This is a public static asset library. No login, Firebase, or storage service is used.
