Below is a tutorial on how to add and remove repositories in Rocky Linux 9. This guide is designed to be clear and concise, covering the essential steps for managing repositories using the DNF package manager.



# Managing Repositories in Rocky Linux 9

This tutorial explains how to add and remove repositories in Rocky Linux 9 using the DNF package manager. Repositories are sources from which you can install and update software packages. Properly managing repositories ensures access to additional software and updates while maintaining system stability.

## Prerequisites
- Rocky Linux 9 installed.
- Root or sudo privileges.
- Basic familiarity with the terminal.

## Step 1: Understanding Repositories in Rocky Linux
Rocky Linux uses the DNF package manager to handle software packages. Repositories are defined in `.repo` files located in the `/etc/yum.repos.d/` directory. Each file contains repository details, such as the URL, GPG key, and enabled status.

Default repositories include:
- **BaseOS**: Core system packages.
- **AppStream**: Additional applications and modules.
- **Extras**: Extra packages for enterprise Linux.

## Step 2: Adding a Repository
You can add repositories to access additional software, such as EPEL (Extra Packages for Enterprise Linux) or third-party repositories.

### Example: Adding the EPEL Repository
1. **Install the EPEL release package**:
   Run the following command to install the EPEL repository:
   ```
   sudo dnf install epel-release
   ```
   This automatically adds the EPEL `.repo` file to `/etc/yum.repos.d/`.

2. **Verify the repository**:
   Check that the repository is added and enabled:
   ```
   sudo dnf repolist
   ```
   Look for `epel` in the output.

3. **Update the package cache**:
   Refresh the repository metadata:
   ```
   sudo dnf makecache
   ```

### Adding a Custom Repository
To add a third-party repository manually (e.g., for a specific software like RPM Fusion):
1. **Create a `.repo` file**:
   Create a new file in `/etc/yum.repos.d/` (e.g., `custom.repo`) using a text editor:
   ```
   sudo nano /etc/yum.repos.d/custom.repo
   ```

2. **Add repository details**:
   Insert the repository configuration. For example:
   ```
   [custom-repo]
   name=Custom Repository
   baseurl=https://example.com/repo/$releasever/$basearch/
   enabled=1
   gpgcheck=1
   gpgkey=https://example.com/repo/RPM-GPG-KEY-custom
   ```
   - `name`: Descriptive name for the repository.
   - `baseurl`: URL of the repository.
   - `enabled=1`: Enables the repository (set to `0` to disable).
   - `gpgcheck=1`: Enables GPG signature verification.
   - `gpgkey`: URL or file path to the GPG key.

3. **Save and exit**:
   Save the file (`Ctrl+O`, then `Ctrl+X` in nano).

4. **Import the GPG key** (if applicable):
   If the repository uses a GPG key for package verification:
   ```
   sudo rpm --import https://example.com/repo/RPM-GPG-KEY-custom
   ```

5. **Refresh the repository list**:
   Update the DNF cache:
   ```
   sudo dnf makecache
   ```

6. **Verify the new repository**:
   Check that the repository appears:
   ```
   sudo dnf repolist
   ```

## Step 3: Removing a Repository
To remove a repository, you delete or disable its `.repo` file.

### Option 1: Disable a Repository
Disabling a repository keeps the configuration but prevents DNF from using it.
1. **Edit the `.repo` file**:
   Open the repository file:
   ```
   sudo nano /etc/yum.repos.d/custom.repo
   ```
2. **Set `enabled=0`**:
   Change the `enabled` line to:
   ```
   enabled=0
   ```
3. **Save and refresh**:
   Save the file and update the cache:
   ```
   sudo dnf makecache
   ```

### Option 2: Remove a Repository
To completely remove a repository:
1. **Locate the `.repo` file**:
   List files in the repository directory:
   ```
   ls /etc/yum.repos.d/
   ```
2. **Delete the file**:
   Remove the specific `.repo` file (e.g., `custom.repo`):
   ```
   sudo rm /etc/yum.repos.d/custom.repo
   ```
3. **Refresh the repository list**:
   Update the DNF cache:
   ```
   sudo dnf makecache
   ```

4. **Verify removal**:
   Confirm the repository is no longer listed:
   ```
   sudo dnf repolist
   ```

## Step 4: Troubleshooting Common Issues
- **GPG key errors**:
  - If you see "GPG key not found" errors, ensure the key is imported (`rpm --import <key-URL>`).
  - Disable GPG checking temporarily for testing (`gpgcheck=0` in the `.repo` file).
- **Repository not found**:
  - Verify the `baseurl` is correct and accessible (`curl <baseurl>`).
  - Check network connectivity and DNS resolution (`ping <server>`).
- **Conflicting packages**:
  - If a new repository causes conflicts, use `dnf remove <package>` to remove conflicting packages or disable the problematic repository.

## Step 5: Best Practices
- **Backup before changes**: Always back up `/etc/yum.repos.d/` before modifying:
  ```
  sudo cp -r /etc/yum.repos.d /etc/yum.repos.d.bak
  ```
- **Use trusted repositories**: Stick to well-known repositories like EPEL or RPM Fusion to avoid security risks.
- **Keep repositories updated**: Regularly update the system to ensure compatibility:
  ```
  sudo dnf update
  ```
- **Clean up unused repositories**: Remove or disable repositories no longer needed to reduce complexity.

## Conclusion
Adding and removing repositories in Rocky Linux 9 is straightforward using DNF and the `/etc/yum.repos.d/` directory. By following these steps, you can extend your system’s software sources or streamline its configuration. Always verify repository sources and test changes in a controlled environment.

