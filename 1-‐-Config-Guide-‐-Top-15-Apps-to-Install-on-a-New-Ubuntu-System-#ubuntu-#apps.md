A fresh Ubuntu install is a blank canvas, and the right apps can turn it into a powerhouse. Below is a curated list of **15 excellent apps**—covering productivity, development, media, and system tools—along with **clean installation instructions** for each.

---

# 🚀 Top 15 Apps to Install on a New Ubuntu System

## 1. **Git**
Essential for developers and version control.

**Install:**
```bash
sudo apt update
sudo apt install -y git
```

---

## 2. **VS Code**
A powerful, lightweight code editor.

**Install:**
```bash
sudo apt install -y wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /usr/share/keyrings/
sudo sh -c 'echo "deb [arch=amd64 signed-by=/usr/share/keyrings/packages.microsoft.gpg] \
https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install -y code
```

---

## 3. **Google Chrome**
Fast, widely supported browser.

**Install:**
```bash
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install -y ./google-chrome-stable_current_amd64.deb
```

---

## 4. **Gnome Tweaks**
Customize your desktop environment.

**Install:**
```bash
sudo apt install -y gnome-tweaks
```

---

## 5. **Synaptic Package Manager**
A powerful GUI for managing packages.

**Install:**
```bash
sudo apt install -y synaptic
```

---

## 6. **VLC Media Player**
Plays virtually any media format.

**Install:**
```bash
sudo apt install -y vlc
```

---

## 7. **GIMP**
A full-featured image editor.

**Install:**
```bash
sudo apt install -y gimp
```

---

## 8. **Docker**
For containerized development.

**Install:**
```bash
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

---

## 9. **Steam**
For gaming on Linux.

**Install:**
```bash
sudo apt install -y steam
```

---

## 10. **OBS Studio**
For streaming and screen recording.

**Install:**
```bash
sudo apt install -y obs-studio
```

---

## 11. **Timeshift**
Snapshot-based system backup tool.

**Install:**
```bash
sudo apt install -y timeshift
```

---

## 12. **htop**
A better system monitor than the default.

**Install:**
```bash
sudo apt install -y htop
```

---

## 13. **Neofetch**
Displays system info in the terminal.

**Install:**
```bash
sudo apt install -y neofetch
```

---

## 14. **Flatpak**
Access to a huge library of sandboxed apps.

**Install:**
```bash
sudo apt install -y flatpak
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo
```

---

## 15. **LibreOffice (latest version)**
Ubuntu ships with LibreOffice, but you can install the newest version via PPA.

**Install:**
```bash
sudo add-apt-repository ppa:libreoffice/ppa -y
sudo apt update
sudo apt install -y libreoffice
```

---

If you want, I can also build you a **single script** that installs all 15 apps in one go.


## RESOURCES
https://www.tecmint.com/ubuntu-apps-for-beginners/