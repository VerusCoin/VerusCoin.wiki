Welcome to the VerusCoin wiki!

# Wallets
[VerusCoin's web site](veruscoin.io) has the latest multi-coin Verus enhanced Agama wallets for Linux, Mac and Windows. The [GUI Wallet Guide](https://github.com/VerusCoin/VerusCoin/wiki/GUI-Wallet-Guide) explains how to install and use the wallet.

Version 0.3.4-beta was released June 10, 2018. We recommend it, the hashing algorithm has been sped up noticeably.

# cli
[VerusCoin's web site](veruscoin.io) also hosts the latest command line interface or cli tools for Linux, Mac and Windows. The cli uses the same Verus enhanced komodod daemon as the Verus enhanced Agama wallet but little else - no GUI, just two commands and a handful of scripts to make it easier to use them. The [Mining and Staking page](https://github.com/VerusCoin/VerusCoin/wiki/Mining-and-Staking) explains how to install and use the Verus cli.

Version 0.3.4-beta was released June 10, 2018. We recommend it, the hashing algorithm has been sped up noticeably.

## Community Forum
[VerusCoin has a forum on Discord](https://discord.gg/VRKMP2S)

## Helpful Pointers
Specific notes for [Linux](https://github.com/VerusCoin/VerusCoin/wiki/Linux-Notes), [Mac](https://github.com/VerusCoin/VerusCoin/wiki/Mac-Notes) and [Windows](https://github.com/VerusCoin/VerusCoin/wiki/Windows-Notes) are available.

## VerusCoin Explorer
The [VerusCoin Block Explorer](https://explorer.veruscoin.io/) lets you review all of the blocks that have been mined and staked so far.

## wiki topics
We have an assortment of topics covered in this wiki

### [GUI Wallet Guide](https://github.com/VerusCoin/VerusCoin/wiki/GUI-Wallet-Guide)
Getting started, mining, staking, shielding, sending and resets - useful stuff for wallet users.

### Per OS Guides
Rudimentary guides for [Linux](https://github.com/VerusCoin/VerusCoin/wiki/Linux-Notes), [Mac](https://github.com/VerusCoin/VerusCoin/wiki/Mac-Notes) and [Windows](https://github.com/VerusCoin/VerusCoin/wiki/Windows-Notes).

### [Mining and Staking](https://github.com/VerusCoin/VerusCoin/wiki/Mining-and-Staking)
Discussion of VerusCoin enhanced Agama wallet mining and command line interface or cli mining. 

# Agama Github Archives
The VerusCoin community relies on several pieces of open source software to function. The open source code is maintained on [github under the VerusCoin organization](https://github.com/VerusCoin).

## VerusCoin Organization
The VerusCoin organization manages the open source software, pushes, commits and merges code changes, builds updates, and publishes build outputs and assemblies as the wallets and cli bundles hosted on the [VerusCoin web site](https://veruscoin.io/.). We are striving for a community support model so please feel free to pitch in and help the community on the discord forums.

## [VerusCoin/VerusCoin](https://github.com/VerusCoin/VerusCoin)
[This archive - VerusCoin/VerusCoin](https://github.com/VerusCoin/VerusCoin) - is used to build the Verus enhanced Komodod daemon and komodo-cli. It also generates the verus-cli-* flavors using the komodod and komodo-cli built form this archive.

This module is written in C++ and contains the interesting and advanced cryptographic functions in the combined solution. Three different versions of the daemon are built for Linux, Mac and Windows.

The enhanced daemon is is also a key component of downstream VerusCoin builds.

## [VerusCoin/EasyDEX-GUI](https://github.com/VerusCoin/EasyDEX-GUI)
The GUI multiple coin wallet code is created from this archive. It uses React and JS to provide a platform independent UI via [Electron framework](https://electronjs.org/).

## [VerusCoin/Agama](https://github.com/VerusCoin/Agama)
The top level wrapper for the Verus enhanced Agama wallet. The outputs of the VerusCoin/VerusCoin build (all three of them) and the EasyDEX-GUI build are used to create three wallet assemblies for Linux, Mac and Windows. Once the electron packaging has been performed, the result is either converted to a .tar.gz (Linux), a .dmg (Mac) or a .zip (Windows) for publishing.

The wallet is written in JS but also includes assorted bash scripts and utilities.

# VerusCoin Github Archives
The VerusCoin also maintains several other github archives related to the VerusCoin community.

## [VerusCoin Explorer](https://github.com/VerusCoin/explorer)
NodeJS with MongoDB back end, this web site provides access to the near real time transaction log including nicely decoded and organized details on individual transactions.

[The VerusCoin Explorer service is hosted on the veruscoin.io web site.](https://explorer.veruscoin.io/)

## [Media Assets](https://github.com/VerusCoin/Media-Assets)
A collection of graphic media VerusCoin images in assorted sizes and formats. They all look roughly like this:
![VerusCoin Graphic](https://github.com/VerusCoin/Media-Assets/blob/master/Logos/PNG/VRSC_128x128.png)
Except they vary in size. They can be used directly from the github blob URL; the above image is simply referred to the URL https://github.com/VerusCoin/Media-Assets/blob/master/Logos/PNG/VRSC_128x128.png using simple markdown support.

## [VerusCoin/electrumx](https://github.com/VerusCoin/electrumx)
Reimplementation of the electrum-server.

### Donations
VerusCoin Development Donation Address:
RFimRuEuSGvpENQdRmyqrFGm8y9JmE6cTC
