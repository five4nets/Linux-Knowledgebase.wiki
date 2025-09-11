# Config Guide - Web Server Install

### Step 1: Install NGINX

The first step is to install NGINX on your system. The commands vary depending on your Linux distribution.

  * **For Debian/Ubuntu:**
    ```bash
    sudo apt update
    sudo apt install nginx
    ```
  * **For CentOS/RHEL/Fedora:**
    ```bash
    sudo yum install epel-release
    sudo yum install nginx
    ```
  * **For Arch Linux:**
    ```bash
    sudo pacman -S nginx
    ```

Once the installation is complete, NGINX will automatically start. You can verify its status with `sudo systemctl status nginx`. If it's not running, you can start it with `sudo systemctl start nginx`.

-----

### Step 2: Configure the Firewall

You need to allow traffic on ports 80 (HTTP) and 443 (HTTPS) through your firewall. The method for this depends on your firewall software.

  * **For UFW (Uncomplicated Firewall) on Ubuntu/Debian:**
    NGINX registers with UFW, making configuration simple.

      * **`Nginx Full`**: Opens both port 80 (HTTP) and 443 (HTTPS).
      * **`Nginx HTTP`**: Opens only port 80 (HTTP).
      * **`Nginx HTTPS`**: Opens only port 443 (HTTPS).

    <!-- end list -->

    ```bash
    sudo ufw allow 'Nginx Full'
    sudo ufw enable
    ```

    You can check the status with `sudo ufw status`.

  * **For `firewalld` on CentOS/RHEL/Fedora:**

    ```bash
    sudo firewall-cmd --permanent --add-service=http
    sudo firewall-cmd --permanent --add-service=https
    sudo firewall-cmd --reload
    ```

    Verify the changes with `sudo firewall-cmd --list-all`.

-----

### Step 3: Configure the Web Server

NGINX uses server blocks (similar to Apache's virtual hosts) to manage configurations for different domains or subdomains. A basic configuration is often provided by default.

  * **Default Configuration File:**
      * The main configuration file is located at `/etc/nginx/nginx.conf`.
      * Server block files are typically stored in `/etc/nginx/sites-available/` and are enabled by creating a symbolic link to `/etc/nginx/sites-enabled/`.

#### Creating a Custom Server Block

1.  **Create a Directory for Your Website:**
    Let's create a directory for a sample website called `mywebsite.com`.
    ```bash
    sudo mkdir -p /var/www/mywebsite.com/html
    ```
2.  **Create a Sample HTML File:**
    Create a basic `index.html` file to test the server block.
    ```bash
    echo "<h1>Welcome to My Website!</h1>" | sudo tee /var/www/mywebsite.com/html/index.html
    ```
3.  **Adjust Permissions:**
    Set the correct ownership to the NGINX user (`www-data` on Debian/Ubuntu, `nginx` on CentOS).
    ```bash
    sudo chown -R www-data:www-data /var/www/mywebsite.com/html
    sudo chmod -R 755 /var/www/mywebsite.com
    ```
4.  **Create the NGINX Server Block File:**
    Create a new server block file for your website.
    ```bash
    sudo nano /etc/nginx/sites-available/mywebsite.com
    ```
    Add the following configuration. This is a basic setup that listens on port 80 and serves files from our new directory.
    ```nginx
    server {
        listen 80;
        listen [::]:80;

        root /var/www/mywebsite.com/html;
        index index.html index.htm index.nginx-debian.html;

        server_name mywebsite.com www.mywebsite.com;

        location / {
            try_files $uri $uri/ =404;
        }
    }
    ```
5.  **Enable the Server Block:**
    Create a symbolic link from the `sites-available` directory to the `sites-enabled` directory.
    ```bash
    sudo ln -s /etc/nginx/sites-available/mywebsite.com /etc/nginx/sites-enabled/
    ```
6.  **Test NGINX Configuration and Restart:**
    Before restarting, always test your configuration for syntax errors.
    ```bash
    sudo nginx -t
    ```
    If the test is successful, restart NGINX to apply the changes.
    ```bash
    sudo systemctl restart nginx
    ```

-----

### Step 4: Access Your Local Server

You can now access your new website. If you are on the same machine, you can use `localhost` or the server's IP address. If you are on another machine in the same network, use the server's IP address.

  * **Find Your IP Address:**

    ```bash
    ip addr show
    ```

    Look for the `inet` address under your active network interface (e.g., `eth0` or `enp0s3`).

  * **Access the Website:**
    Open a web browser and navigate to `http://your_server_ip`. You should see the "Welcome to My Website\!" message.