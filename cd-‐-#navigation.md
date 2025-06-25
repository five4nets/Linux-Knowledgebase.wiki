Sure! Here's a complete Markdown tutorial for using the `cd` command in Linux:


# 📁 Linux `cd` Command Tutorial

The `cd` (change directory) command is one of the most essential tools in Linux. It allows users to navigate the filesystem from the command line.

---

## 🧰 Basic Syntax

```bash
cd [OPTION] [DIRECTORY]
```

- **DIRECTORY**: The path to the directory you want to move into.
- **OPTION**: Optional flags like `-L` or `-P` for symbolic link behavior.

---

## 🔄 Common Use Cases

### 1. Go to the Home Directory
```bash
cd
cd ~
```

### 2. Move to a Specific Directory
```bash
cd /var/log
```

### 3. Use a Relative Path
```bash
cd Documents/Projects
```

### 4. Go Up One Level
```bash
cd ..
```

### 5. Go Up Multiple Levels
```bash
cd ../../
```

### 6. Return to the Previous Directory
```bash
cd -
```

### 7. Handle Spaces in Directory Names
```bash
cd "My Documents"
cd My\ Documents
```

### 8. Use Absolute vs. Relative Paths
- Absolute:  
  ```bash
  cd /home/user/Documents
  ```
- Relative:  
  ```bash
  cd Documents
  ```

---

## ⚙️ Options

| Option | Description |
|--------|-------------|
| `-L`   | Follow symbolic links (default) |
| `-P`   | Use the physical directory structure (ignore symlinks) |

---

## 🧠 Tips

- Use `pwd` to print your current directory:
  ```bash
  pwd
  ```
- Use tab completion to auto-complete directory names.
- Use `alias` to create shortcuts:
  ```bash
  alias docs="cd ~/Documents"
  ```

---

## 📚 References

- [GeeksforGeeks: cd Command in Linux](https://www.geeksforgeeks.org/cd-command-in-linux-with-examples/)
- [Linux Handbook: cd Command Examples](https://linuxhandbook.com/cd-command-examples/)
- [Linuxize: cd Command in Linux](https://linuxize.com/post/linux-cd-command/)
- [Baeldung: Guide to cd Command](https://www.baeldung.com/linux/cd-command-tutorial)

---

Happy navigating! 🧭
```

Let me know if you'd like a version that includes `pushd` and `popd` for advanced directory stack navigation!