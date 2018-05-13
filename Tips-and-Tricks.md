On this page you will find some tips (and sometimes tricks ;-p) to better use Ásbrú Connection Manager.  Feel free to contribute by [submitting your tips](https://github.com/asbru-cm/asbru-cm/issues) !

## How to merge two (yaml) configuration files ?

By [@Prototype-X](https://github.com/Prototype-X)

Task: append hosts and groups from ````pac-src.yml```` to ````pac-dst.yml````

- Open ````pac-src.yml```` and copy all between tags ````environments:```` and ````tmp:````
- Paste to ````pac-dst.yml```` between last host variables: [] and ````tmp:````
- Find in ````pac-src.yml````: ````__PAC__ROOT__:````, copy children UUID
- Find in ````pac-dst.yml````: first ````__PAC__ROOT__:````, paste children UUID
- Find in ````pac-dst.yml```` second ````__PAC__ROOT__:```` and remove it
- Save file ````pac-dst.yml````
- Import connections from ````pac-dst.yml````
