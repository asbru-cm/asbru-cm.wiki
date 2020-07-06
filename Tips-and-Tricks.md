On this page you will find some tips (and sometimes tricks ;-p) to better use Ásbrú Connection Manager.  Feel free to contribute by [submitting your tips](https://github.com/asbru-cm/asbru-cm/issues) !

## How do I keep a safe copy of my connections list ?

By default, all your connections are saved in ```~/.config/asbru/asbru.yml```.  Keeping a safe copy of this file will ensure you can restore them from a fresh copy of Ásbrú Connection Manager.

## My changes to ```~/.config/asbru/asbru.yml``` are ignored, what is wrong ?

Before loading ```~/.config/asbru/asbru.yml```, Ásbrú reads a cached version of the same file from ```~/.config/asbru/asbru.nfreeze```.  So if you make any manual change to ```~/.config/asbru/asbru.yml```, please make sure you delete ```~/.config/asbru/asbru.nfreeze``` before starting Ásbrú to ensure that your changes are properly loaded.

## What are and how to use a "Cluster" in Ásbrú Connection Manager ?

See article [Create and Manage Clusters](https://github.com/asbru-cm/asbru-cm/wiki/Create-and-Manage-Clusters) written by [Hans Peyrot](https://github.com/hanspr)

## Can I use Two-factor Authentication with Ásbrú Connection Manager ?

Yes, see an example in the article [Two-factor Authentication](https://github.com/asbru-cm/asbru-cm/wiki/Two-factor-authentication)

## How to merge two (yaml) configuration files ?

By [@Prototype-X](https://github.com/Prototype-X)

Task: append hosts and groups from ````asbru-src.yml```` to ````asbru-dst.yml````

- Open ````asbru-src.yml```` and copy all between tags ````environments:```` and ````tmp:````
- Paste to ````asbru-dst.yml```` between last host variables: [] and ````tmp:````
- Find in ````asbru-src.yml````: ````__PAC__ROOT__:````, copy children UUID
- Find in ````asbru-dst.yml````: first ````__PAC__ROOT__:````, paste children UUID
- Find in ````asbru-dst.yml```` second ````__PAC__ROOT__:```` and remove it
- Save file ````asbru-dst.yml````
- Import connections from ````asbru-dst.yml````

## How to use a Putty Private Key (.ppk) in Ásbrú Connection Manager

You will have to convert your Putty Key to an OpenSSH Key first. How this would work is perfectly explained here:

https://superuser.com/questions/232362/how-to-convert-ppk-key-to-openssh-key-under-linux/232365#232365
