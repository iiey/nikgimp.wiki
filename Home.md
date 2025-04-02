# Frequently Asked Questions (FAQ)

## Installation

### Q: How to find the GIMP plug-ins directory?
**A:** `GIMP > Edit > Preferences > Folders > Plug-ins`

There will be a list of directories where GIMP looks for plugins.
![gimp-plugins-ref](https://github.com/user-attachments/assets/ae3b8c82-7174-4d2e-8624-5e87dd8f4a7f)

### Q: How to install this plugin?
**A:** `GIMP_INSTALLATION_PATH/lib/gimp/3.0/plug-ins/nikplugin/nikplugin.py`
1. Create a folder named `nikplugin/` in your GIMP plugins directory.
2. Copy the `nikplugin.py` script into it.
![plugins-install](https://github.com/user-attachments/assets/ff11cb48-1148-4652-88c1-3e225a397f5b)

### Q: What files need to be copied?
**A:** On the whole [nikgimp repository](https://github.com/iiey/nikgimp), only the `nikplugin.py` file is needed.

### Q: How do I make the script executable on Linux/macOS?
**A:** Run the following command in the terminal:
```sh
chmod +x PATH_TO/nikplugin.py
```

### Q: How do I access the plugin after installation?
**A:** Restart GIMP, then find the plugin under `Filters > NikCollection` in the menu.
<div style="display: flex; gap: 1rem;">
    <img src="https://github.com/user-attachments/assets/ba2686c7-f228-4f29-bee3-04caffba2d39" alt="menu-filter-nik" style="width: 50%; height: auto;">
    <img src="https://github.com/user-attachments/assets/4e604ded-e592-43f2-a9c3-8e714edab35d" alt="nik-dialog" style="width: 50%; height: auto;">
</div>
