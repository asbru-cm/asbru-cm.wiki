# About Ásbrú Connection Manager

## What is Ásbrú Connection Manager ?

Ásbrú Connection Manager is a user interface that helps organizing remote terminal sessions and automating repetitive tasks.

## Why did you call that project "Ásbrú" ?

In Norse mythology, [Ásbrú](https://en.wikipedia.org/wiki/Bifr%C3%B6st) refers to a burning rainbow bridge that connects Midgard (Earth) and Asgard, the realm of the gods.

## Is this a fork of PAC (Perl Auto Connector) Manager ?

Yes.

As [David Torrejon Vaquerizas](https://github.com/perseo22), the author of PAC Manager, could not find time, for some reasons that we respect, to continue the work on his project and was not open for external contributions ([see this](https://github.com/perseo22/pacmanager/issues/57)), a fork was needed to ensure the future and give the opportunity to the community to take over.

# Upgrade from PAC Manager

## How can I upgrade from PAC Manager to Ásbrú-CM ?

PAC Manager and Ásbrú-CM share the same configuration files and Ásbrú-CM should correctly handle the legacy PAC Manager files.  If you plan to revert to PAC Manager later, or even "just in case", it is highly advisable to backup your configuration files before doing any test with Ásbrú-CM.

By default, those configuration files are located in ```~/.config/pac```.

## Colors are different in Ásbrú-CM terminals vs PAC Manager terminals

See [#13](https://github.com/asbru-cm/asbru-cm/issues/13) and [#94](https://github.com/asbru-cm/asbru-cm/issues/94).

# Technical

## What operating systems are supported ?

Ásbrú Connection Manager should work fine on any GNU/Linux based system that supports [gtk2-perl](http://gtk2-perl.sourceforge.net/).

As of today, the core Ásbrú Connection Manager is releasing packages and necessary dependencies for the following systems:

- [Debian Stretch](https://wiki.debian.org/DebianStretch)
- [Debian Buster](https://wiki.debian.org/DebianBuster)
- [Ubuntu "Trusty" 14.04 LTS](http://releases.ubuntu.com/trusty/)
- [Ubuntu "Xenian" 16.04 LTS](http://releases.ubuntu.com/xenial/)
- [Ubuntu "Bionic" 18.04](http://releases.ubuntu.com/bionic/)
- [Ubuntu "Cosmic" 18.10](http://releases.ubuntu.com/cosmic/)
- [Ubuntu "Disco" 18.09](http://releases.ubuntu.com/disco/)
- [Ubuntu "Eoan" 19.10](http://releases.ubuntu.com/eoan/)
- [Linux Mint 18.2 Sonya](https://linuxmint.com/release.php?id=29)
- [Linux Mint 18.3 Sylvia](https://linuxmint.com/release.php?id=31)
- [Linux Mint 19 Tara](https://linuxmint.com/release.php?id=32)
- [Linux Mint 19.1 Tessa](https://linuxmint.com/release.php?id=34)
- [Fedora 29](https://docs.fedoraproject.org/en-US/fedora/f29/release-notes/)
- [Fedora 30](https://docs.fedoraproject.org/en-US/fedora/f30/release-notes/)
- [Fedora 31](https://docs.fedoraproject.org/en-US/fedora/f31/release-notes/)
- [CentOS 7](https://wiki.centos.org/Manuals/ReleaseNotes/CentOS7.1908]
- [CentOS 8](https://wiki.centos.org/Manuals/ReleaseNotes/CentOS8.1905)
- [Manjaro](https://manjaro.org/)

Please contact us if you can help building package for other distributions.

## Why don't you support the legacy version XYZ of my favorite distribution ?

The Ásbrú Connection Manager project team only supports the distributions that are actively maintained.  Support for any version reaching its end of life will be dropped.

For your information, here are links to the EOL policies and dates of the major distributions:

- Debian: https://wiki.debian.org/DebianReleases
- Ubuntu: https://ubuntu.com/about/release-cycle
- Fedora: https://fedoraproject.org/wiki/End_of_life
- Linux Mint: https://www.linuxmint.com/download_all.php

## What IDE (including editor and debugger) do you use to develop Ásbrú Connection Manager ?

[Eclipse](https://www.eclipse.org) with [EPIC](http://www.epic-ide.org/).

Let us know if you need help to get started with this environment.

# How can I contribute to the project ?

## New features / bug fixes

The main language is Perl so if you have some knowledge in that language or if you want to learn by doing, look into the [open issues](https://github.com/asbru-cm/asbru-cm/issues) marked as "Help Wanted" and submit a [pull request](https://help.github.com/articles/about-pull-requests/).

## Code quality

Please also note that code quality is important; we create a [coding standard](https://github.com/asbru-cm/asbru-cm/blob/master/CODING_STANDARD.md) that describes how we expect to code to be.   Our code is not yet fully compliant with this standard so if you just want to review the code and contribute by suggesting minor quality improvements, we will be happy to merge your pull requests as well.

## Triaging issues

Reported issues are very important and need care; we need to understand them correctly, confirm the bug (if any), confirm the interest of an enhancement, be sure it does not go stale.  If you are not a developer, please consider helping in that area and participate actively to the issue triage work.

See our [issue triage policies](https://github.com/asbru-cm/asbru-cm/wiki/Issue-Triage-Policies) for more information.

## Documentation

As of today, there is no "official" documentation about Ásbrú Connection Manager.  If you are fluent in English, love to teach to others and/or want to discover all the hidden features of the software, you may want to starting writing documentation !

Any contribution or improvement on the existing documentation would also be very much appreciated.

## Packaging

If you know (or want to learn) how to package Ásbrú Connection Manager for a particular platform, let us know so we can add this platform in our list of supported environments.

## Promotion

Let the world know this project exists !  There are many ways but here are a few simple ideas:

- Star the project on GitHub (https://github.com/asbru-cm/asbru-cm/stargazers)
- Mark the project as an alternative of ... (https://alternativeto.net/software/asbru-connection-manager/)
- Explain why you believe Ásbrú Connection Manager should be better ranked in the list of best SSH clients for Linux (https://www.slant.co/topics/11030/~ssh-clients-for-linux)
- Write a review of the project and let us know so we can add it to [our references](https://github.com/asbru-cm/asbru-cm/wiki/Press-Articles-&-References).

## Financial

You can support the project financially on Liberapay (https://liberapay.com/asbru-cm).
Even a symbolic contribution will be greatly appreciated.

# Roadmap

## When will you release the next stable version of Ásbrú Connection Manager ?

Unless a blocking issue would be found, our plan is to release a stable version of Ásbrú Connection Manager (on average) every 4 months.

Please make sure new features are developed by contributing to the project :)  And don't hesitate to let us know which feature you believe should be included in our next (milestone)[https://github.com/asbru-cm/asbru-cm/milestones].

## Perl is not very popular, why don't you migrate to <write your favorite technology> ?

Our main objective is to build a new community project based on [PAC Manager](https://github.com/perseo22/pacmanager) that would guarantee that David's work is not lost and gets properly supported.

The first step to meet that objective is to take the software "as is" and have a proper packaging workflow.

We also strongly believe that a technology migration will be required to ensure some future to Ásbrú but this will just be a positive consequence of a successful community.

If you have knowledge and time to work on a new version that would be based on your favorite technology, please join us so we can start this together.

## When will you release a version for Windows and Mac ?

This is not foreseen today.

The expected amount of work is probably important since we are relying on many system commands like ssh, nc, vncviewer, xfreerdp, etc.  So we'll need to find cross-platform replacement for all of them.

If you have any knowledge on how to package Perl and Gtk3 project on those platforms and wanted to contributed, let us know !
