Once you have Obsidian downloaded with the Excalidraw plugin, you should be able to view the `.md` files inside this repository. However, you may want to further customize your Obsidian Vault. You can [read more here](Customizations.md) for optional customization. Feel free to share your own customizations and aesthetics for others to use/look at!

Notice the `.gitignore` file. Included are `.obsidian` which will hold your personal themes, etc. and `.trash` for anything you delete on your end (basically a backup). Ensure neither directory is pushed to this repository so others that pull don't get their themes, etc. changed (and don't get their trash filled up). 
If you decide to use any third-party applications (e.g., [SyncThing](https://syncthing.net/)) which create their own files/directories inside the vault, please inform the other contributors and edit the `.gitignore` file to ensure those temporary files do not get pushed to this repository. 

Lastly, the `.obsidian` directory also holds your plugin (core and community) settings. If you install any plugins that may be required to view/edit notes (e.g., the Excalidraw plugin), please inform the other contributors and edit the `Requirements` section of this `README`.  

If you want to share your own settings, themes, etc. please create your own directory under the `/Extras/Customizations` directory. Add any instructions here.
# Themes
> [!warning]- Theme Warning
> Installing Themes (and any other Community Plugin) is done at your own risk. These are third-party themes created by other people that could potentially hold malicious code. Install/Enable them at your own risk.

Go to Settings -> Appearance -> Themes -> Click `Manage`to view any theme you like or just select the Theme that you want to use in the drop down menu.
1) I (Tonnie) use [Minimal](https://minimal.guide/home) theme by [Kepano](https://community.obsidian.md/users/kepano)(CEO of Obsidian) with a few custom changes. Some things to note:
	1) You'll need the [Minimal Theme Settings Plugin](https://community.obsidian.md/plugins/obsidian-minimal-settings), also by [Kepano](https://community.obsidian.md/users/kepano). Allows further customization of the theme. However, this will likely break/overwrite custom CSS that you write.
	Simply replace the files in your `.obsidian` directory with the files I've uploaded under `/Extras/Customizations/tonnie_settings` to use my exact settings/themes/etc.
# Community Plugins
> [!warning]- Plugin Warning
> Installing Community Plugins is done at your own risk. These are third-party plugins created by other people that could potentially hold malicious code. Install/Enable them at your own risk.

Ensure you enable plugins after you install them. 
1) (Mandatory) [Excalidraw](https://community.obsidian.md/plugins/obsidian-excalidraw-plugin)  by [zsviczian](community.obsidian.md/users/zsviczian). Some notes require this; you cannot properly view those notes without this plugin. Refer back to [the README](/README.md) of you need instructions on how to install this.
2) (Optional)  [Minimal Theme Settings](https://community.obsidian.md/plugins/obsidian-minimal-settings)  by [Kepano](https://community.obsidian.md/users/kepano). Only get if you are using the Minimal Theme (by Kepano) above; there is no point in getting this plugin if you are not using that theme. 
3) (Optional) [Notebook Navigator](https://community.obsidian.md/plugins/notebook-navigator) by [Johan Sanneblad](https://community.obsidian.md/users/johansan). Provides lots of Quality of life features, helping with navigating through your vault. Recommend to go to `Settings` -> `Core Plugins` -> Disable `Files` as Notebook Navigator will replace it.
# Custom CSS
If you have your own custom themes or plugins, double-check that there will be no conflicts with custom CSS that you write. 
- First, ensure you have a `snippets` directory (in `.obsidian/snippets`) and create one if it doesn't exist. 
- Then, create a `.css` file (filename doesn't matter), e.g., `personalCSS.css` where you will add all your custom `.css` to personally customize the aesthetics of your vault. 
- If you're interested in any of the `css` code below, copy and paste it to your `.css` file.
- Lastly, under Settings -> Appearance -> CSS snippets, enable the `.css` file(s) that you created.

1) Adjust usable text width - By default, there is a lot of unused space when you write your first note(s). Change the value below (depending on your preferences) so the text takes up more (or less) horizontal space.
```CSS
body {
  --file-line-width: 1800px;
}
```
2) Insert your own stuff here...