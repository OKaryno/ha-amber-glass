# Amber Glass

A warm, dark liquid glass theme for Home Assistant: frosted, translucent cards over a soft amber and copper glow.

<!-- After uploading a screenshot as screenshot.png, remove this comment line and the closing one below.
![Amber Glass dashboard](screenshot.png)
-->

## Features

- Frosted glass cards with a light edge and soft shadow
- Warm background gradient, no image file needed
- Amber accent color (`#f5a623`)
- Opaque menus and dialogs for good readability
- Always dark, no matter what your device is set to
- Pure YAML, no card-mod or other add-ons required

## Installation

### Requirement

Your `configuration.yaml` needs these lines. If you already have a `frontend:` section, add only the `themes:` line to it.

```yaml
frontend:
  themes: !include_dir_merge_named themes
```

Create the folder `/config/themes` if it does not exist, then restart Home Assistant.

### HACS (custom repository)

1. Open HACS, then the three-dot menu → **Custom repositories**.
2. Paste the URL of this repository and choose the type **Theme**.
3. Search for **Amber Glass** and download it.
4. Run the action `frontend.reload_themes` in the developer tools.

### Manual

1. Copy `themes/amber_glass.yaml` to `/config/themes/`.
2. Run the action `frontend.reload_themes` in the developer tools.

### Activate

Open your user profile and select **Amber Glass** as the theme.

## Customization

Edit these values in `amber_glass.yaml`, then reload the themes. An update through HACS overwrites your changes.

| What | Variable |
| --- | --- |
| Blur | `ha-card-backdrop-filter` |
| Card transparency | `ha-card-background` (last number in each `rgba()`) |
| Corner radius | `ha-card-border-radius` |
| Accent color | `primary-color`, `accent-color` |
| Background glow | `lovelace-background` |

If an older tablet feels slow, lower the blur or set `ha-card-backdrop-filter` to `none`.

<img width="1612" height="788" alt="Download" src="https://github.com/user-attachments/assets/83d1a91e-99f3-4236-83ad-36b007613a75" />

