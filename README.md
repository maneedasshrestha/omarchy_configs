# Omarchy's Configuration Files

A clean and minimal collection of configuration files for a modern Linux desktop environment focused on productivity and aesthetics.

## 🖥️ Desktop Environment

**Window Manager**: Hyprland (Wayland)
- Modern tiling window manager with smooth animations
- GPU-accelerated for buttery smooth performance
- Highly customizable and efficient workflow

**Status Bar**: Waybar
- Clean and informative status bar
- Custom modules for system monitoring
- Seamlessly integrated with Hyprland

**Notifications**: Mako
- Lightweight notification daemon for Wayland
- Minimal and non-intrusive design

**OSD**: SwayOSD
- On-screen display for volume, brightness, etc.
- Clean visual feedback for system changes

## 🔧 Core Applications

### Terminal
- **Alacritty**: GPU-accelerated terminal emulator
- **Kitty**: Feature-rich terminal with advanced capabilities
- **Starship**: Cross-shell prompt with git integration and system info

### Development
- **Neovim**: Modern vim-based editor with extensive customization
- **Git**: Version control with global configuration

## 🎨 Theming & Fonts

- **Font Configuration**: Custom font setup via fontconfig
- **Omarchy Font**: Custom font file included
- **Consistent theming** across all applications

## 📁 File Structure

```
~/.config/
├── hypr/           # Hyprland window manager config
├── waybar/         # Status bar configuration
├── mako/           # Notification daemon settings
├── swayosd/        # On-screen display config
├── alacritty/      # Terminal emulator config
├── kitty/          # Alternative terminal config
├── nvim/           # Neovim editor configuration
├── git/            # Git global settings
├── fontconfig/     # Font configuration
├── starship.toml   # Shell prompt config
└── omarchy.ttf     # Custom font file
```

## 🚀 Installation

1. **Backup your existing configs** (if any):
   ```bash
   mv ~/.config ~/.config.backup
   ```

2. **Clone this repository**:
   ```bash
   git clone https://github.com/maneedasshrestha/omarchy_configs.git ~/.config
   ```

3. **Install required packages**:
   ```bash
   # Arch Linux / EndeavourOS
   sudo pacman -S hyprland waybar mako alacritty kitty neovim starship
   
   # Or use your distribution's package manager
   ```

4. **Reload your session** or restart to apply changes

## 🎯 Features

- **Minimal & Clean**: Focus on essential tools only
- **Performance Optimized**: GPU acceleration where possible
- **Developer Friendly**: Neovim, Git, and shell prompt configurations
- **Modern Wayland**: Full Wayland support with Hyprland
- **Consistent Theming**: Unified look across all applications

## 🔄 Updates

This configuration is actively maintained and updated. Pull the latest changes:

```bash
cd ~/.config
git pull origin master
```

## 📸 Screenshots

![Desktop Setup](setup.png)

## 🤝 Contributing

Feel free to suggest improvements or report issues. This is a personal configuration, but ideas are always welcome!

---

**Note**: This configuration is tailored for my specific workflow and preferences. You may need to adjust paths, keybindings, or themes to match your setup.