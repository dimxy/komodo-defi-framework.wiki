
### Building Trezor emulator hints
Note that I tried only legacy emulator
* Install and always work from Poetry shell to build emulator
* the executable is `trezor-firmware/legacy/firmware/trezor.elf` (no params)
* Note that Emulator requires window GUI (can't run on VPC). Update: you can set env SDL_VIDEODRIVER=dummy and run it nointeractive
* to configure Emulator - create a wallet you need to use Trezor Suite (web or GUI). Trezor Suite needs the bridge which can be downloaded from trezor.io (as dmg for macos. I installed it and the bridge started automatically. I could not connect with the bridge autostarted with no params, so I copied it from the install directory and removed the app). I ran bridge as `./trezord  -e 21324`. Note that you need to run trezord before Trezor Suite (if it is desktop version) as it loads its own version which cannot connect to legacy trezor for some reason (wrong -e default param possibly)
* When started Trezor Suite wait for some time to let it find the trezor emulator.
* Note that rebuilding emulator overrides emulator flash file emulator.img (with your wallet), so copy it before rebuilding 
* When configure the wallet do not set PIN (not supported in adex)
* Do wallet backup when configure to recover the wallet if emulator.img lost - emulator will show on its screen wallet words - write them down
* Before run a komodo-defi test for emulator do stop Trezor Suite. Also be aware emulator may hang sometimes and needs to restart.

<br>
BTW there is trezor-user-env project which provides a web interface to start all emulators version. It requires Xquartz lib installed.
But trezor-user-env is basically not needed, you can run emulator without it just from cmd line.<br><br>

Yet another concise instruction to build and use Trezor Emulator:<br>
[https://github.com/MetaMask/metamask-extension/blob/develop/docs/trezor-emulator.md](https://github.com/MetaMask/metamask-extension/blob/develop/docs/trezor-emulator.md)

### How to dump privkey from bitcoin for tests
Note dumpprivkey is supported only for legacy wallets:<br>
```
./bitcoin-cli -testnet help dumpprivkey 
dumpprivkey "address"

Reveals the private key corresponding to 'address'.
Then the importprivkey can be used with this output
Note: This command is only compatible with legacy wallets.
```

### To run bitcoin testnet node isolated
Stop bitcoind and delete peer files:<br>
~/.bitcoin/testnet3/peers.dat<br> 
~/.bitcoin/testnet3/anchors.dat<br> 
Run command: `./bitcoind -testnet -port=7777 -dnsseed=0`<br>
To clear mempool stop bitcoind and delete  ~/.bitcoin/testnet3/mempool.dat<br> 

