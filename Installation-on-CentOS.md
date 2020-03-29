# Latest release

To install the latest release on a fresh [CentOS](https://www.centos.org/) system, use the following instructions:

```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
curl -s https://packagecloud.io/install/repositories/asbru-cm/asbru-cm/script.rpm.sh | sudo bash
sudo yum install asbru-cm
```

# Snapshot release

To install the latest development snapshot, use the following instructions:

```
sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
curl -s https://packagecloud.io/install/repositories/asbru-cm/snapshots/script.rpm.sh | sudo bash
sudo yum install asbru-cm
```
