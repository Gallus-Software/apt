# Gallus-Software apt repository

Signed apt repository for [Gallus-Commander](https://github.com/Gallus-Software/gallus-commander) (`gcom`), a dual-panel terminal file manager for Linux. Architectures: amd64, arm64, armhf.

```sh
curl -fsSL https://gallus-software.github.io/apt/setup.sh | sudo sh
sudo apt install gallus-commander
```

Ohne `curl`, nur mit `wget`: `wget -q -O - https://gallus-software.github.io/apt/setup.sh | sudo sh`

Without `curl`, with `wget` only: use the same command with `wget -q -O -` instead of `curl -fsSL`.

Key fingerprint: `6397 0BF0 1794 6C45 DAA1 88AD 4877 38E5 8007 AA3C`
