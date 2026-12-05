<div align="center">
    <img src="./assets/robot.png" alt="" width="100">
    <h3>Laputa</h3>
    <p>Studio Ghibli-like theme for Zed, Ghostty, VS Code, Obsidian and Rex</p>
</div>

---

<img src="./assets/demo.png" alt="">

A different take on the Everforest theme with a Studio Ghibli-like feel to it.

## How to install

Clone the repository first:

```sh
git clone https://github.com/diogogomesaraujo/laputa.git
```

### VS Code

1. From inside the cloned `laputa` folder, package and install the extension:

   ```sh
   cd vscode
   npx @vscode/vsce package -o laputa.vsix
   code --install-extension laputa.vsix
   ```

2. Reload VS Code (`Developer: Reload Window`).
3. Open the command palette, run `Preferences: Color Theme` and pick **Laputa**.

### Obsidian

1. Copy the theme into your vault's themes folder:

   ```sh
   mkdir -p /path/to/vault/.obsidian/themes/Laputa
   cp laputa/obsidian/manifest.json laputa/obsidian/theme.css /path/to/vault/.obsidian/themes/Laputa/
   ```

2. Open **Settings → Appearance**, set **Base color scheme** to **Dark**, and pick **Laputa** under **Themes**.

### Zed

1. Open the command palette and run `zed: install dev extension`.
2. Select the `zed` folder inside the cloned repository.
3. Open the theme selector (`theme selector: toggle`) and pick **Laputa**.

### Ghostty

1. Copy the theme into your Ghostty themes folder:

   ```sh
   mkdir -p ~/.config/ghostty/themes
   cp laputa/ghostty/themes/laputa ~/.config/ghostty/themes/
   ```

2. Add this line to `~/.config/ghostty/config`:

   ```
   theme = laputa
   ```

3. Reload the config or restart Ghostty.

### Rex

Rex can import Ghostty theme files directly.

1. Open **Settings → Themes**.
2. Under **Import Theme**, click **Import** and select `laputa/ghostty/themes/laputa` from the cloned repository.
3. Pick **Laputa** from the theme list.

## Credits
- [Everforest](https://github.com/sainnhe/everforest) by Sainnhe
- [Everforest Zed](https://github.com/ThomasAlban/everforest-zed) by Thomas Alban
- [Everforest Blurred](https://github.com/illescasDaniel/everforest-blurred-zed) by Daniel Illescas Romero
- Tonal approach inspired by the [Calcifer](https://github.com/rodrigoaraujo9/calcifer) theme by Rodrigo Araujo
