# About Ásbrú Connection Manager

## What is Ásbrú Connection Manager ?

Ásbrú Connection Manager is a user interface that helps organizing remote terminal sessions and automating repetitive tasks.

## Why did you call that project "Ásbrú" ?

In Norse mythology, [Ásbrú](https://en.wikipedia.org/wiki/Bifr%C3%B6st) refers to a burning rainbow bridge that connects Midgard (Earth) and Asgard, the realm of the gods.

## Is this a fork of PAC (Perl Auto Connector) Manager ?

Yes.

As [David Torrejon Vaquerizas](https://github.com/perseo22), the author of PAC Manager, could not find time, for some reasons that we respect, to continue the work on his project and was not open for external contributions ([see this](https://github.com/perseo22/pacmanager/issues/57)), a fork was needed to ensure the future and give the opportunity to the community to take over.

# Technical

## What operating systems are supported ?

Ásbrú Connection Manager should work fine on any GNU/Linux based system that supports [gtk2-perl](http://gtk2-perl.sourceforge.net/).

As of today, the core Ásbrú Connection Manager is releasing packages and necessary dependencies for the following systems:

- [Debian Stretch](https://wiki.debian.org/DebianStretch)
- [Ubuntu "Trusty" 14.04 LTS](http://releases.ubuntu.com/trusty/)
- [Ubuntu "Xenian" 16.04 LTS](http://releases.ubuntu.com/xenial/)
- [Ubuntu "Artful" 17.10](http://releases.ubuntu.com/artful/)
- [Linux Mint Sonya](https://linuxmint.com/release.php?id=29)
- [Fedora 26](https://docs.fedoraproject.org/f26/release-notes/index.html)
- [Fedora 27](https://docs.fedoraproject.org/f27/release-notes/index.html)
- [Manjaro](https://manjaro.org/)

Please contact us if you can help building package for other distributions.

# Roadmap

## When will you release the first stable version of Ásbrú Connection Manager ?

We believe the [latest release candidate](https://github.com/asbru-cm/asbru-cm/releases) is stable enough but are waiting for more testers to give feedback about how the software is packaged on the various distributions.

Please let us know your experience so we can move quicker to the first stable version !

## Perl is not very popular and Gtk2 is obsolete, why don't you migrate to <write your favorite technology> ?

Our main objective is to build a new community project based on [PAC Manager](https://github.com/perseo22/pacmanager) that would guarantee that David's work is not lost and gets properly supported.

The first step to meet that objective is to take the software "as is" and have a proper packaging workflow.

We also strongly believe that a technology migration will be required to ensure some future to Ásbrú but this will just be a positive consequence of a successful community.

If you have knowledge and time to work on a new version that would be based on your favorite technology, please join us so we can start this together.

## When will you release a version based on Gtk3 ?

This is a major change that will require a lot of time and effort.  There is no clear view on when a new version will be ready.  Or even if it will even be ready ;-p

Please join our efforts by looking at our [migration project](https://github.com/asbru-cm/asbru-cm/projects/1) and feel free to contribute.

