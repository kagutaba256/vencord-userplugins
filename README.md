# Vencord Userplugins

A small collection of [Vencord](https://vencord.dev) userplugins.

## Plugins

### DisableMiddlePaste

Disables middle-click paste in Discord so you don't accidentally paste your primary-selection buffer (or whatever your Linux clipboard has) into the message box when middle-clicking.

Particularly useful on Linux, where X11/Wayland's primary-selection behavior means any text you've highlighted anywhere can end up pasted into Discord with a stray middle-click.

## Installing

These plugins require [building Vencord from source](https://docs.vencord.dev/installing/custom-plugins/). Quick version:

1. Clone Vencord:
   ```sh
   git clone https://github.com/Vendicated/Vencord
   cd Vencord
   pnpm install
   ```

2. Clone this repo into `src/userplugins`:
   ```sh
   git clone https://github.com/YOUR_USERNAME/vencord-userplugins src/userplugins/vencord-userplugins
   ```
   (Or copy just the specific plugin folders you want directly into `src/userplugins/`.)

3. Build:
   ```sh
   pnpm build
   ```

4. Point your Vencord install at the built output:
   - **Vesktop**: Settings → Vencord → Vencord Location → pick `.../Vencord/dist`
   - **Browser / other**: see the [Vencord docs](https://docs.vencord.dev/installing/).

5. Restart your Discord client and enable the plugin in Vencord Settings → Plugins.

## Updating

```sh
cd /path/to/Vencord
git pull
cd src/userplugins/vencord-userplugins && git pull && cd ../../..
pnpm install
pnpm build
```

Then restart your Discord client.

## License

GPL-3.0-or-later, matching Vencord.
