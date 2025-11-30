# Oh My Zsh Automated Installation Script

This project provides a shell script that automates the installation and configuration of Oh My Zsh (OMZ) on an Ubuntu machine. The script also installs and enables two essential OMZ plugins:

#### zsh-autosuggestions

#### zsh-syntax-highlighting

This automation helps you quickly set up a powerful and user-friendly terminal environment.

## 📌 Features

Updates system packages
Installs Git, Curl, and Zsh if missing
Installs Oh My Zsh in unattended mode
Installs two plugins:

- zsh-autosuggestions

- zsh-syntax-highlighting

Automatically updates the .zshrc configuration
Reloads Zsh settings

## 🚀 Installation Instructions

-Save the script as:

omzscript.sh


Make the script executable:

chmod +x omzscript.sh


Run the script:

./omzscript.sh

## 📝 What the Script Does (Step-by-Step)
1. Update & Upgrade the System
Ensures all packages are up to date.

2. Install Git and Curl
Required for installing OMZ and cloning plugins.

3. Check if Zsh is Installed
Installs Zsh only if it’s not already available.

4. Install Oh My Zsh
Uses the official OMZ installer script (unattended mode).

5. Clone Required Plugins
- zsh-autosuggestions
- zsh-syntax-highlighting
Includes fallback if cloning fails.

6. Update .zshrc
Enables the plugins automatically.

7. Reload Zsh Configuration
Applies all new settings instantly.

## 📂 Included Plugins
🔹 zsh-autosuggestions
Gives real-time suggestions based on previously used commands.

🔹 zsh-syntax-highlighting
Highlights commands as you type, similar to an IDE.

## ✅ Requirements

- Ubuntu or Ubuntu-based distribution
- Sudo privileges
- Internet connection