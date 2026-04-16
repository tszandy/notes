For macOS Screen Sharing (which uses the **VNC** protocol under the hood), you need to expose **TCP Port 5900**.

Depending on how you are setting it up, here are the details you should keep in mind:

### 1. The Core Port
* **Port:** `5900`
* **Protocol:** `TCP`
* **Usage:** This is the standard port for the Apple Remote Desktop (ARD) and Screen Sharing services.

### 2. When to Use Other Ports
If you are managing multiple Macs behind a single router using **Port Forwarding**, you cannot point port `5900` to all of them. You would typically map a unique external port to the internal port `5900` for each machine:
* **Mac 1:** External `5901` → Internal `5900`
* **Mac 2:** External `5902` → Internal `5900`

### 3. Security Warning
**Do not expose port 5900 directly to the open internet.** VNC is notoriously insecure and is a frequent target for brute-force attacks. If you must access your Mac remotely, it is highly recommended to use one of the following methods instead:

* **SSH Tunneling:** Expose **Port 22** (SSH) and tunnel the VNC traffic through it. This encrypts the connection and allows you to keep `5900` closed to the outside world.
* **VPN:** Use a VPN to join your local network securely, then connect to the Mac via its local IP address.
* **Tailscale/ZeroTier:** Use a software-defined mesh network. These tools are very popular on macOS for creating a secure "local" connection between devices without any port forwarding required.

### How to Connect
Once the port is handled, you can connect from another Mac by opening **Finder**, pressing `Cmd + K`, and entering:
`vnc://[your-ip-address]` (or `vnc://[your-ip-address]:5901` if using a custom port).