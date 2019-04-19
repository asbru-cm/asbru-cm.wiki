# Latest release

To install the latest release on a fresh [Debian](https://www.debian.org/) system, use the following instructions:

```
sudo apt update
sudo apt install curl
curl -s https://packagecloud.io/install/repositories/asbru-cm/asbru-cm/script.deb.sh | sudo bash
sudo apt install asbru-cm
```

# Snapshot release

To install the latest development snapshot, use the following instructions:

```
sudo apt update
sudo apt install curl
curl -s https://packagecloud.io/install/repositories/asbru-cm/asbru-cm/script.deb.sh | sudo bash
curl -s https://packagecloud.io/install/repositories/asbru-cm/snapshots/script.deb.sh | sudo bash
sudo apt install asbru-cm
```
