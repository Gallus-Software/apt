# Gallus-Software apt repository

Signed apt repository for [Gallus-Commander](https://github.com/Gallus-Software/gallus-commander) (`gcom`), a dual-panel terminal file manager for Linux. Architectures: amd64, arm64, armhf.

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSL https://gallus-software.github.io/apt/gallus-software.asc -o /etc/apt/keyrings/gallus-software.asc
echo "deb [signed-by=/etc/apt/keyrings/gallus-software.asc] https://gallus-software.github.io/apt stable main" | sudo tee /etc/apt/sources.list.d/gallus-software.list
sudo apt update
sudo apt install gallus-commander
```

Key fingerprint: `6397 0BF0 1794 6C45 DAA1 88AD 4877 38E5 8007 AA3C`
