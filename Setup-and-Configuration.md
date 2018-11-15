### Setup
1. Download the Archi plug-in zip file from the [Archi plugin page](https://www.archimatetool.com/plugins/).
2. If you are on Windows and have installed Archi with the installer, you need to run Archi as administrator to install a plug-in. You can do this from the desktop right-click menu on the Archi application or shortcut by selecting “Run as administrator”.
3. In Archi, select “Install Archi Plug-in…” from the main Help menu. Navigate to the downloaded zip file and then, when prompted, allow Archi to restart. The plug-in will then be installed when Archi restarts.
4. The "Collaboration" menu should now be visible

### Configuration
![settings](https://user-images.githubusercontent.com/5757396/48575128-6ef3fe00-e911-11e8-8854-63eac9bc2ace.png)

You can access configuration through the menu "Edit > Preferences".
- The `local repository folder` is by default located in your profile (or equivalent on Mac and Linux). This folder contains local copies of all the models that you have in your workspace. In some aspects, it **is** your workspace. You can move it wherever you want if needed.
- Every commit is signed with your identity. This identity is composed by your `name`and your `email`. Set them as appropriated.
  > Note that you can't change the signature of a commit!
- The plugin will prompt for your credentials each time you have to connect to a server (ie. when refreshing or publishing a model). You can allow the plugin to store your credentials if you want a seemless experience. If you enable this option, you can then also decide to enable background fetch.
  > Background fetch allows Archi to automatically get remote updates to update model status on the fly.
- If the models you work with are stored on a server which is behind a web proxy, you have to configure it accordingly.
  > Note that proxy support is currently experimental and will be use to connect to all of your models.