<<<<<<< HEAD
# royalkai-dimmed
modified version of monokai dimmed black, turned blacker and purple.
=======
# Royalkai Dimmed

Royalkai Dimmed is a black and purple theme for VS Code, edited from **Monokai Dimmed Black**. It replaces the orange accents with purple and darkens the remaining grey borders, hover states and selections.

This standalone colour theme keeps the syntax highlighting from [Microsoft's Monokai Dimmed](https://github.com/microsoft/vscode/blob/main/extensions/theme-monokai-dimmed/themes/dimmed-monokai-color-theme.json). The theme contains all its own rules and has no dependency on another extension. It runs no code.

## Install the packaged theme

1. Open the Command Palette with Cmd+Shift+P on macOS or Ctrl+Shift+P on Windows and Linux.
2. Run **Extensions: Install from VSIX...** and select the downloaded VSIX.
3. Run **Preferences: Color Theme** and choose **Royalkai Dimmed**.
4. If prompted, reload the window. Royalkai Dimmed installs alongside Monokai Dimmed Black, which you can uninstall separately.

## Edit your own copy

Unzip the source and open the folder containing package.json in VS Code. Open **themes/royalkai-dimmed.json**.

- Change colours in `colors` for the interface. For example, `editor.background` sets the editor canvas and `sideBar.background` sets the Explorer. The primary surfaces use `#000000`. The active tab has a purple line across the top.
- To change the purple accent, find and replace `#A970FF` in the `colors` section only.
- In `tokenColors`, look for a rule by name or scope to change syntax. Run **Developer: Inspect Editor Tokens and Scopes** over some code to see which rule it uses. Semantic highlighting is enabled, just as in Monokai Dimmed.
- To give your theme a different name, change `displayName` and `contributes.themes[0].label` in package.json and `name` in the theme file.

Press **F5** or use **Run > Start Debugging**. In the Extension Development Host window, choose your theme with **Preferences: Color Theme**. Save changes in the original editor to preview them. If needed, run **Developer: Reload Window** in the preview.

## Keep edits without packaging

If you installed the VSIX, uninstall **Royalkai Dimmed** first to avoid two copies. For standard desktop VS Code, put your edited folder directly inside the extensions directory. The folder should contain package.json, themes, README.md and LICENSE.txt.

- macOS or Linux — `~/.vscode/extensions/royalkai-dimmed/`
- Windows — `%USERPROFILE%\.vscode\extensions\royalkai-dimmed\`

Restart VS Code and select **Royalkai Dimmed**. Edit this copy and run **Developer: Reload Window** after saving. Keep a backup outside the extensions folder.

## Troubleshooting

If some panels still look grey, check your user and workspace settings for conflicting `workbench.colorCustomizations` entries. Check `editor.tokenColorCustomizations` and `editor.semanticTokenColorCustomizations` for syntax overrides. Remove only entries you no longer need. Native operating system controls, extension webviews and terminal programs can apply their own backgrounds. Selections, hover feedback, search results, warnings and diffs retain contrasting highlights.

## Credits

Edited from Monokai Dimmed Black, which was adapted from Microsoft's built-in Monokai Dimmed theme. See LICENSE.txt for the MIT licence and copyright notice.
>>>>>>> 96a530b (Initial commit)
