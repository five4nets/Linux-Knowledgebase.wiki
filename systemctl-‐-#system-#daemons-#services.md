

# Tutorial: Using the Linux `systemctl` Command

This tutorial provides an in-depth guide to using the `systemctl` command in Linux to manage system services, including explanations, examples, and references.

## Introduction to `systemctl`

The `systemctl` command is a central tool in Linux systems using `systemd` to manage services, daemons, and other system resources. It allows users to start, stop, enable, disable, and inspect services, as well as manage system states.

- **Purpose**: Control and query the `systemd` init system and service manager.
- **Syntax**: `systemctl [OPTIONS] COMMAND [UNIT...]`
- **Common Options**:
  - `--user`: Operates on user services.
  - `-t TYPE`: Filters by unit type (e.g., `service`, `socket`).
  - `--state STATE`: Filters by unit state (e.g., `active`, `failed`).

**Reference**: [systemd man page](https://www.freedesktop.org/software/systemd/man/systemctl.html)

## Common `systemctl` Commands

Below are the most frequently used `systemctl` commands, their explanations, and examples.

### 1. **Listing Services**

- **Command**: `systemctl list-units --type=service`
- **Explanation**: Displays all loaded service units, their status, and descriptions.
- **Example**:
  ```bash
  systemctl list-units --type=service
  ```
  **Output Sample**:
  ```
  UNIT                     LOAD   ACTIVE SUB     DESCRIPTION
  sshd.service             loaded active running OpenSSH Daemon
  nginx.service            loaded active running nginx - high performance web server
  ```

- **Alternative**: List all services, including inactive ones.
  ```bash
  systemctl list-unit-files --type=service
  ```

**Reference**: [Arch Linux Wiki - systemd](https://wiki.archlinux.org/title/systemd)

### 2. **Starting a Service**

- **Command**: `systemctl start [SERVICE]`
- **Explanation**: Starts a service immediately in the current session.
- **Example**:
  ```bash
  sudo systemctl start nginx
  ```
  **Note**: Requires `sudo` for system services. This starts the `nginx` web server.

- **Verification**:
  ```bash
  systemctl status nginx
  ```
  **Output Sample**:
  ```
  ● nginx.service - nginx - high performance web server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-06-25 13:40:00 EDT; 10s ago
  ```

### 3. **Stopping a Service**

- **Command**: `systemctl stop [SERVICE]`
- **Explanation**: Stops a running service immediately.
- **Example**:
  ```bash
  sudo systemctl stop nginx
  ```
  **Verification**:
  ```bash
  systemctl status nginx
  ```
  **Output Sample**:
  ```
  ● nginx.service - nginx - high performance web server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: inactive (dead) since Wed 2025-06-25 13:45:00 EDT; 5s ago
  ```

### 4. **Restarting a Service**

- **Command**: `systemctl restart [SERVICE]`
- **Explanation**: Stops and then starts a service, useful for applying configuration changes.
- **Example**:
  ```bash
  sudo systemctl restart sshd
  ```
  **Note**: Restarts the SSH daemon, applying any updated configurations.

### 5. **Reloading a Service**

- **Command**: `systemctl reload [SERVICE]`
- **Explanation**: Reloads a service’s configuration without interrupting its operation (if supported).
- **Example**:
  ```bash
  sudo systemctl reload nginx
  ```
  **Note**: Reloads `nginx` configuration without dropping active connections.

- **Alternative**: Use `reload-or-restart` to reload if possible, or restart if reload isn’t supported.
  ```bash
  sudo systemctl reload-or-restart nginx
  ```

### 6. **Enabling a Service**

- **Command**: `systemctl enable [SERVICE]`
- **Explanation**: Configures a service to start automatically at boot.
- **Example**:
  ```bash
  sudo systemctl enable nginx
  ```
  **Output**:
  ```
  Created symlink /etc/systemd/system/multi-user.target.wants/nginx.service → /lib/systemd/system/nginx.service.
  ```

### 7. **Disabling a Service**

- **Command**: `systemctl disable [SERVICE]`
- **Explanation**: Prevents a service from starting at boot.
- **Example**:
  ```bash
  sudo systemctl disable nginx
  ```
  **Output**:
  ```
  Removed /etc/systemd/system/multi-user.target.wants/nginx.service.
  ```

### 8. **Checking Service Status**

- **Command**: `systemctl status [SERVICE]`
- **Explanation**: Shows detailed information about a service’s state, including whether it’s running, logs, and errors.
- **Example**:
  ```bash
  systemctl status apache2
  ```
  **Output Sample**:
  ```
  ● apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled; vendor preset: enabled)
     Active: active (running) since Wed 2025-06-25 13:50:00 EDT; 1h ago
     Main PID: 1234 (apache2)
     Tasks: 55 (limit: 4915)
     Memory: 25.3M
     CGroup: /system.slice/apache2.service
  ```

### 9. **Viewing Failed Services**

- **Command**: `systemctl --failed`
- **Explanation**: Lists all services that failed to start or encountered errors.
- **Example**:
  ```bash
  systemctl --failed
  ```
  **Output Sample**:
  ```
  UNIT                LOAD   ACTIVE SUB    DESCRIPTION
  mysql.service       loaded failed failed MySQL Community Server
  ```

**Reference**: [DigitalOcean - systemd Essentials](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)

## Advanced Usage

### 1. **Managing User Services**

- **Command**: `systemctl --user [COMMAND] [SERVICE]`
- **Explanation**: Manages services for the current user (no `sudo` required).
- **Example**:
  ```bash
  systemctl --user start my-script.service
  ```

### 2. **Masking a Service**

- **Command**: `systemctl mask [SERVICE]`
- **Explanation**: Prevents a service from being started manually or automatically.
- **Example**:
  ```bash
  sudo systemctl mask apache2
  ```
  **Note**: Creates a symlink to `/dev/null`, disabling the service completely.

- **Unmasking**:
  ```bash
  sudo systemctl unmask apache2
  ```

### 3. **System Power Management**

- **Commands**:
  - `systemctl reboot`: Reboots the system.
  - `systemctl poweroff`: Shuts down the system.
  - `systemctl suspend`: Suspends the system.
- **Example**:
  ```bash
  sudo systemctl reboot
  ```

### 4. **Analyzing Boot Performance**

- **Command**: `systemd-analyze blame`
- **Explanation**: Shows time taken by each service during boot.
- **Example**:
  ```bash
  systemd-analyze blame
  ```
  **Output Sample**:
  ```
  12.345s networkd.service
   8.901s systemd-udev-trigger.service
  ```

**Reference**: [Freedesktop systemd-analyze](https://www.freedesktop.org/software/systemd/man/systemd-analyze.html)

## Troubleshooting Tips

- **Service Fails to Start**:
  - Check logs: `journalctl -u [SERVICE]`
  - Example: `journalctl -u nginx`
- **Unit File Errors**:
  - Validate unit files: `systemd-analyze verify /etc/systemd/system/[SERVICE].service`
- **Permission Issues**:
  - Ensure proper permissions for service files and executables.

**Reference**: [Red Hat - Managing Services with systemd](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/system_administrators_guide/chap-managing_services_with_systemd)

## Conclusion

The `systemctl` command is a powerful tool for managing services and system states in `systemd`-based Linux distributions. By mastering its commands, you can efficiently control services, troubleshoot issues, and optimize system performance.

For further reading:
- [systemd Official Documentation](https://www.freedesktop.org/wiki/Software/systemd/)
- [Ubuntu systemd Guide](https://ubuntu.com/server/docs/service-management)

