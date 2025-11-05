Here is an in-depth, step-by-step tutorial on installing and using Terraform on Ubuntu 24.04 to configure a Cisco IOS XE router with your exact specifications.

This guide is broken into four main parts:

1.  **Router Prerequisites:** Configuring your ISR 4000 to be managed by Terraform.
2.  **Terraform Installation:** Installing Terraform on your Ubuntu 24.04 machine.
3.  **Project Setup:** Writing the HCL code to define your router's configuration.
4.  **Deployment:** Running Terraform to apply the configuration.

-----

### ❗️ Part 1: Router Prerequisites (On the ISR 4000)

Before Terraform can communicate with your router, you **must** enable the **RESTCONF API**. Terraform does not use the CLI (SSH); it uses this modern, structured API.

Your IOS XE version (`17.12.05a`) fully supports this.

1.  **Log in to your router's CLI** (via console or SSH).
2.  Enter global configuration mode (`configure terminal`).
3.  Run the following commands:

<!-- end list -->

```cisco
! 1. Enable the RESTCONF API
restconf

! 2. Enable the secure HTTPS server (required for RESTCONF)
ip http secure-server

! 3. Create a "bootstrap" admin user for Terraform to use.
!    This is NOT the 'slewis' user you want to create.
!    This is an *existing* user that Terraform logs in AS.
username tf-admin privilege 15 secret YourStrongAdminPass!

! 4. Point AAA to the local user database for API logins
!    (This is often the default, but it's critical to verify)
aaa new-model
aaa authentication login default local
aaa authorization exec default local

! 5. Ensure you have initial IP connectivity.
!    Terraform needs to be able to reach the router over HTTPS.
!    We will configure Gi1/0/3, but you need *some* IP to connect to
!    initially. For this example, we assume the router is *already*
!    reachable at 192.168.54.253.
interface GigabitEthernet1/0/3
 description MGMT
 ip address 192.168.54.253 255.255.255.0
 no shutdown
end

! 6. Save the configuration
write memory
```

> **Critical:** Your Ubuntu machine must be able to reach the router at `https://192.168.54.253`. You may need to use a different, pre-existing management IP for the *first* connection.

-----

### 2️⃣ Part 2: Install Terraform on Ubuntu 24.04

We will use the official HashiCorp repository to ensure you get updates easily.

1.  **Open your terminal** on Ubuntu 24.04.

2.  **Install prerequisite packages:**

    ```sh
    sudo apt-get update
    sudo apt-get install -y gpg wget
    ```

3.  **Add the HashiCorp GPG key:**

    ```sh
    wget -O- https://apt.releases.hashicorp.com/gpg | \
    gpg --dearmor | \
    sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null
    ```

4.  **Add the HashiCorp repository:**

    ```sh
    echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
    https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
    sudo tee /etc/apt/sources.list.d/hashicorp.list
    ```

5.  **Install Terraform:**

    ```sh
    sudo apt-get update
    sudo apt-get install terraform
    ```

6.  **Verify the installation:**

    ```sh
    terraform -v
    ```

    You should see the installed Terraform version, e.g., `Terraform v1.8.5`.

-----

### 3️⃣ Part 3: Configure the Terraform Project

Now, let's create the configuration files (HCL) that describe your router.

1.  **Create a new directory** for your project and move into it:

    ```sh
    mkdir cisco-isr-tf
    cd cisco-isr-tf
    ```

2.  Inside this directory, create four files:

    #### `provider.tf`

    This file tells Terraform to download the Cisco IOS XE provider.

    ```hcl
    terraform {
      required_providers {
        # This is the official Cisco provider for IOS XE
        iosxe = {
          source  = "cisco-ios-xe/iosxe"
          version = "~> 0.8.0" # Use a recent version
        }
      }
    }

    # This block configures the provider with your router's details
    provider "iosxe" {
      # We use 'https://' and variables defined in the next file
      url      = "https://\${var.router_ip}"
      username = var.router_user
      password = var.router_pass

      # IMPORTANT: Use 'true' for labs with self-signed certificates
      # Use 'false' in production with a valid certificate
      insecure = true
    }
    ```

    #### `variables.tf`

    This file defines the input variables we'll use.

    ```hcl
    variable "router_ip" {
      type        = string
      description = "The IP or FQDN of the router's RESTCONF interface."
    }

    variable "router_user" {
      type        = string
      description = "The bootstrap admin username for Terraform."
      sensitive   = true # Hides this value in logs
    }

    variable "router_pass" {
      type        = string
      description = "The bootstrap admin password for Terraform."
      sensitive   = true # Hides this value in logs
    }
    ```

    #### `terraform.tfvars`

    This file contains your secrets. **Add this file to `.gitignore`\!**

    ```hcl
    # IP address of the router Terraform will connect to
    router_ip = "192.168.54.253"

    # The "bootstrap" user we created in Part 1
    router_user = "tf-admin"
    router_pass = "YourStrongAdminPass!"
    ```

    #### `main.tf`

    This is the main file defining your router's configuration. This translates all your requirements into HCL resources.

    ```hcl
    # 1. Hostname
    resource "iosxe_hostname" "main" {
      hostname = "waterwalker"
    }

    # 2. Domain Name
    resource "iosxe_ip_domain" "main" {
      name = "giveshawnmoney.com"
    }

    # 3. DNS Servers
    resource "iosxe_ip_name_server" "main" {
      servers = ["192.168.54.1", "192.168.54.2"]
    }

    # 4. Loopback Interface (for SSH source)
    resource "iosxe_interface_loopback" "lo0" {
      name        = 0
      description = "LOOPBACK_INTF"
      ip_address  = "10.54.1.200"
      ip_mask     = "255.255.255.255"
      shutdown    = false
    }

    # 5. Management Interface
    resource "iosxe_interface_gigabitethernet" "mgmt" {
      name        = "1/0/3"
      description = "MGMT"
      ip_address  = "192.168.54.253"
      ip_mask     = "255.255.255.0"
      shutdown    = false
    }

    # 6. Username
    resource "iosxe_username" "slewis" {
      name      = "slewis"
      privilege = 15
      secret {
        encryption = "5" # Use Type 5 (MD5) for the secret
        secret     = "GiveShawnMoney!!#"
      }
    }

    # 7. VTY Line Configuration
    resource "iosxe_line" "vty_0_4" {
      first   = 0
      last    = 4
      login   = "local" # Corresponds to 'login local'
      transport_input = ["ssh"] # Corresponds to 'transport input ssh'
    }

    # 8. SSH Configuration
    resource "iosxe_ssh" "main" {
      version          = 2
      source_interface = "Loopback0"

      # This ensures the Loopback0 interface exists before
      # we try to use it as a source-interface
      depends_on = [
        iosxe_interface_loopback.lo0
      ]
    }

    # 9. Crypto Key Generation
    resource "iosxe_crypto_key" "main" {
      # This name must be the router's FQDN
      name    = "waterwalker.giveshawnmoney.com"
      modulus = 2048

      # This ensures the hostname and domain name are set
      # *before* this key is generated
      depends_on = [
        iosxe_hostname.main,
        iosxe_ip_domain.main
      ]
    }
    ```

-----

### 4️⃣ Part 4: Deploy the Configuration

You are now ready to run Terraform.

1.  **Initialize the Project:**
    Open your terminal in the `cisco-isr-tf` directory and run:

    ```sh
    terraform init
    ```

    This reads your `provider.tf` file and downloads the `cisco-ios-xe` provider.

2.  **Plan the Changes:**
    Next, run `terraform plan`. This is a **dry run**. Terraform connects to the router, reads its *current* state, and compares it to your *desired* state (in `main.tf`). It will show you exactly what it will add or change.

    ```sh
    terraform plan
    ```

    **Output (abbreviated):**

    ```
    Terraform will perform the following actions:

      # iosxe_crypto_key.main will be created
      + resource "iosxe_crypto_key" "main" { ... }

      # iosxe_hostname.main will be created
      + resource "iosxe_hostname" "main" { ... }

      # ...and 7 other resources...

    Plan: 9 to add, 0 to change, 0 to destroy.
    ```

3.  **Apply the Configuration:**
    If the plan looks correct, run `terraform apply`. This will execute the changes.

    ```sh
    terraform apply
    ```

    Terraform will show you the plan again and ask for confirmation. Type `yes` and press Enter.

    ```
    Do you want to perform these actions?
      Terraform will perform the actions described above.
      Only 'yes' will be accepted to approve.

      Enter a value: yes

    iosxe_hostname.main: Creating...
    iosxe_ip_domain.main: Creating...
    iosxe_interface_loopback.lo0: Creating...
    # ...resources are created...
    iosxe_crypto_key.main: Creating...

    Apply complete! Resources: 9 added, 0 changed, 0 destroyed.
    ```

**Congratulations\!** Your Cisco ISR 4000 router is now configured entirely by Terraform. You can SSH to the router (e.g., `ssh slewis@192.168.54.253`) and run `show running-config` to verify all your settings have been applied.