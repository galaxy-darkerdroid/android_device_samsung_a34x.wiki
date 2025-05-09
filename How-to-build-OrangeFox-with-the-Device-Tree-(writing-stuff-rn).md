### 0. Prepare the build environment (Debian-based Linux distros)

***
__`cd ~`__

__`sudo apt install git aria2 -y`__

__`git clone https://gitlab.com/OrangeFox/misc/scripts`__

__`cd scripts`__

__`sudo bash setup/android_build_env.sh`__

__`sudo bash setup/install_android_sdk.sh`__

### 1. Sync OrangeFox sources and minimal manifest

***
`mkdir ~/OrangeFox_sync`

`cd ~/OrangeFox_sync`

`git clone https://gitlab.com/OrangeFox/sync.git # (or, using ssh, "git clone git@gitlab.com:OrangeFox/sync.git")`

`cd ~/OrangeFox_sync/sync/`

`./orangefox_sync.sh --branch 12.1 --path ~/fox_12.1`

###  2. Place device trees and kernel

***
`cd ~/fox_12.1 `

`git clone https://github.com/purpledroid-gsilovertr/android_device_samsung_a34x.git device/samsung/a34x`

### 3. Build it

***
`cd ~/fox_12.1`

`/bin/bash` # if your Linux shell isn't bash
  
`export ALLOW_MISSING_DEPENDENCIES=true`
  
`export FOX_BUILD_DEVICE=a34x`
  
`export LC_ALL="C"`

`source build/envsetup.sh` # for all brances

`lunch twrp_a34x-eng && mka adbd recoveryimage` # for the 12.1 branch, if the device has a separate recovery partition

### 4. Take the OrangeFox build

***
If there were no errors during compilation, the final recovery image would be present in `out/target/product/a34x/OrangeFox-R11.3-Unofficial-a34x.img`

## From the OrangeFox Wiki (https://wiki.orangefox.tech/en/dev/building)
