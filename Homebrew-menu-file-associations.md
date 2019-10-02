Since version 2.1.1 (Not yet released as of writing) of the theme installer it's possible to use the file associations feature of the homebrew menu (nx-hbmenu). 
With this you can install nxtheme files from any path on your sd directly from the homebrew menu. \
To enable them create a file called `/config/nx-hbmenu/fileassoc/nxtheme.cfg` on your sd card with the following content:
```
fileassoc={
  app_path="/switch/NXThemesInstaller/NXThemesInstaller.nro";
  
  targets=(
    {
      file_extension=".nxtheme";
    },
    {
      file_extension=".ttf";
    },
    {
      file_extension=".szs";
    }
  );
};
```
Remember to replace `/switch/NXThemesInstaller/NXThemesInstaller.nro` with the actual file path of the nro on your sd.