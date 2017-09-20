If you don't want to use any of the pre-built package, here are instructions to start Ásbrú Connection Manager from the sources.

### Prerequisites

- Perl 5.22 or above (https://www.perl.org/)
- Perl interface to the GNOME libraries (http://gtk2-perl.sourceforge.net/)
- Gnome2::Vte (https://github.com/GNOME/perl-Gnome2-Vte)
- OpenSSH client
- Telenet client
- FTP client

### Clone repository

    $ git clone https://github.com/asbru-cm/asbru-cm.git

### Start application

    $ cd asbru-cm
    $ ./absru

### Additional information for Debian systems

If you are using a Debian-based system, here are more specific instructions to install prerequisites:

#### System packages

    # apt install perl gtk2-engines-pixbuf libvte9 libcairo-perl libgtk2-perl libglib-perl libpango-perl libgnome2-gconf-perl libsocket6-perl libexpect-perl libnet-proxy-perl libyaml-perl libcrypt-cbc-perl libcrypt-blowfish-perl libgtk2-perl libgtk2-gladexml-perl libgtk2-ex-simple-list-perl libnet-arp-perl libossp-uuid-perl openssh-client telnet ftp libcrypt-rijndael-perl libxml-parser-perl libgtk2-unique-perl

#### Gnome2::Vte

0) The VTE dev package is required to get Gnome2::Vte compiled for your environment

    ````
    $ sudo apt install libvte-dev
    ````

1) Start CPAN shell

    ````
    $ perl -MCPAN -e shell
    ````

2) The very fist time you start CPAN, it will ask you some questions.  Please chose the best option for your environement, in this example, we will assume the following choices:

    ````
    Would you like to configure as much as possible automatically?   --> yes
    What approach do you want?   --> sudo
    ````

3) In the CPAN shell, install Gnome2::Vte

    ````
    cpan[1] > install Gnome2::Vte
    ````

    This will download the latest version (0.11), compile it and install it under /usr/local/lib.

4) Cleaning up:

    (those steps are optional, think carefully about your own environment !  This may potentially break your system. **You have been warned**)

    If you don't need the development packages anymore:

    ````
    $ sudo apt purge libvte-dev
    $ sudo apt autoremove
    ````

    If it was the first time you used CPAN and you don't want to keep .cpan configuration, sources, etc.

    ````
    $ rm -rf .cpan
    ````