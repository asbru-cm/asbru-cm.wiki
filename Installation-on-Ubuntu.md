# Latest release

To install the latest release on a fresh [Ubuntu](https://www.ubuntu.com/) system, use the following instructions:

```
sudo apt-add-repository multiverse
sudo apt install -y curl
curl -1sLf 'https://dl.cloudsmith.io/public/asbru-cm/release/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt install asbru-cm
```

# Snapshot release

To install the latest development snapshot, use the following instructions:

```
sudo apt-add-repository multiverse
sudo apt install -y curl
curl -1sLf 'https://dl.cloudsmith.io/public/asbru-cm/snapshots/cfg/setup/bash.deb.sh' | sudo -E bash
sudo apt install asbru-cm
```
