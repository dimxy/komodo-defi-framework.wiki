
### Building Trezor emulator hints
Note that I tried only legacy emulator
* Install and always work from Poetry shell to build emulator
* the executable is `trezor-firmware/legacy/firmware/trezor.elf` (no params)
* Note that Emulator requires window GUI (can't run on VPC)
* to configure Emulator - create a wallet you need to use Trezor Suite (web or GUI). Trezor Suite needs bridge which can be downloaded from trezor.io. I ran bridge as `./trezord  -e 21324`
* Note that rebuilding emulator overrides emulator flash file emulator.img (with your wallet), so copy it before rebuilding 
* When configure the wallet do not set PIN (not supported in adex)
* Do wallet backup when configure to recover the wallet if emulator.img lost - emulator will show on its screen wallet words - write them down

<br>
BTW there is trezor-user-env project which provides web interface to start all emulators version. It requres Xquartz lib
But trezor-user-env is basically not needed, you can run emulator without it