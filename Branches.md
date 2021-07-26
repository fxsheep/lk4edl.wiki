## restart-pblpatch-sdboot 
This branch uses alephsecurity's PBL remap hotpatch method to disable secure boot, and restart PBL to perform a warm boot.  
There's an additional patch to force PBL to boot from external SDCard.  

## restart 
This is one of my initial attempts to boot patched PBL and therefore SBL1, it works due to memory caches that do not refresh that fast.  

## new-rpm 
Some attempts to play with the RPM processor (Cortex-M3). Supports loading RPM FW via fastboot right now, the FW will not work in lk4edl for now.  
Todo: Initialize SPMI communication and SMEM regions to meet RPM FW's requirements. (These are done in SBL1 originally)  

## elfload-no-sbl1 
One attempt to replace SBL1 + PBL directly with lk4edl. Supports loading ELF images from fastboot atm. Turned out it's beyond my reach for now.  

## lk-as-tz 
Use lk as Trustzone image. Since SBL1 still accepts AArch32 tz images(to be compatible with 32bit SoCs), we can load lk4edl as a TZ image.  
This has the benefit of making use of SBL1's hardware initialization routines.  

## lk-as-tz-rpmfun 
Mainly new-rpm + lk-as-tz, RPM works this way. (Without actual QSEE!)  

## reset-debug-boot
This realizes a brand new way of using EDL or any EL3 elevation exploits. Refer to https://github.com/fxsheep/lk4edl/wiki/Reset-Debug