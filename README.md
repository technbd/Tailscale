## Tailscale: 

Tailscale is a secure, zero-config VPN built on top of WireGuard. It lets you connect servers, PCs, containers, and even Kubernetes clusters into a private mesh network (tailnet) without opening ports or managing complex firewall rules.


### Why people use Tailscale:

- Very easy setup (no traditional VPN server needed)
- End-to-end encrypted (WireGuard-based)
- Works behind NAT, CGNAT, and firewalls
- Identity-based access (Google, GitHub, Microsoft, etc.)
- Perfect for remote servers, homelabs, Kubernetes, DevOps
- Built-in features: subnet router, exit node, SSH, ACLs


### Common use cases:

- Access private servers (DB, SSH, web apps) securely
- Connect on-prem + cloud servers
- Replace OpenVPN / IPSec VPN
- Secure admin access without exposing public IPs



### Prerequisites:
The following are minimum requirements for using this procedure:

- The ability to run commands as the `root` user or use `sudo` to elevate privileges
- A Tailscale account




---
---




## Install Tailscale on Linux:


### Install Tailscale: 

To install Tailscale, we first need to add its `dnf` repository (note: For Rocky 9, replace rhel/8 with rhel/9):

```
dnf install -y yum-utils

dnf config-manager --add-repo https://pkgs.tailscale.com/stable/rhel/8/tailscale.repo
```


```
dnf install -y tailscale
```


```
tailscale version
```



```
systemctl enable tailscaled
systemctl start tailscaled
systemctl status tailscaled
```



Or, 


_Automated install using script:_
```
curl -fsSL https://tailscale.com/install.sh | sh
```



### Login & connect to your tailnet:

- This will show a login URL
- Open it in a browser
- Sign in with Google / GitHub / Microsoft etc.
- Once authenticated, the machine gets a 100.x.x.x IP.



_After installation completes, start the Tailscale client:_
```
tailscale up
```



_To prevent interruptions, you can **disable key expiry** by running the command:_
```
tailscale up --auth-key=<your_key>

tailscale up --auth-key=<your_key> --advertise-exit-node
```




_Verify the connection status:_
```
tailscale status
```



### Useful Tailscale Commands:

_Show Tailscale IP:_
```
tailscale ip
```


```
tailscale ping <hostname>
```



_Disconnect:_
```
tailscale down
```


_Remove device:_
```
tailscale logout
```




---
---




## Enable SSH via Tailscale:

Tailscale SSH lets you manage SSH access to your machine, secure SSH access through your tailnet without exposing SSH to the public internet.


```
tailscale set --ssh
```


```
ssh root@<hostname>
```






## Use as Subnet Router:

Expose your private LAN and Approve routes from Tailscale Admin Panel. You can **disable key expiry** to ensure continuous connectivity.


If your Linux system has a `/etc/sysctl.d`, use:
```
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.conf

sudo sysctl -p /etc/sysctl.conf
```


_Advertise subnet routes:_
```
tailscale up --advertise-routes=192.168.10.0/24
```







### Ref:
- [Tailscale VPN](https://docs.rockylinux.org/8/guides/security/tailscale_vpn/)
- [Install Tailscale](https://tailscale.com/kb/1031/install-linux)
