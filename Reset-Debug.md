# Intro 
Reset debug is a hardware feature provided by some SoCs that allows a program loaded into parts of the SoC internal RAM to run when certain "reboot" happens.  
The program is usually preloaded when the device boots up normally, being part of the bootloader, or can be a standalone image.  

After reset debug feature is turned on, when an abnormal reboot happens (e.g. watchdog bite, SoC over-temperature), the SoC will take a special reset path.  

When this reset happens, PMIC will perform a warm reset, only send reset signals to the SoC and various peripherals on the board, but not actually repower. Meanwhile, the SoC's internal power management logic will "freeze" the DDR memory like deep sleep, so that all data will be preserved. Unlike normal warm reset, parts of the internal RAM containing debug code will be preserved. Registers with reset debug config will stay as well. When the CPU starts again, AP BootROM will detect active reset debug state, and jump directly to the debug code in internal RAM.  

Then the debug code can do various things to aid development.  

It's unknown how and when this feature will be enabled "officially", but from open source code we can see that it's not hard to enable.  

What it help us is that, such a reset is much deeper than simply jump to PBL again (no reset), while also giving/preserving AArch32 EL3. Hopefully it could reset the EMMC and quite some blocks in the SoC so that weird hardware problems due to "dirty reboot" can be solved.  

# Usage 
As far as we know for now, the reset debug needs to be enabled by writing to two registers:  
[GCC_RESET_DEBUG](https://github.com/android-linux-stable/msm-3.18/blob/60a8d8af3751b9dc22894fe68b3964ea94ae7888/include/dt-bindings/clock/msm-clocks-hwio-9640.h#L311)  
[TCSR_RESET_DEBUG_SW_ENTRY](https://github.com/coreboot/coreboot/blob/51f3b3225504707ce6df81b12e373ce8ff1ee58c/src/mainboard/google/mistral/reset.c#L18)  
The first one is part of the Global Clock Controller registers, which is probably used to tell SoC reset logic to go the special path on which kind of resets. The second one is quite straightforward from its name, it's the entry point that will be jumped to from BootROM. However, bit[0] has to be set to 1 to tell the BootROM (and possibly hardware?) reset debug is on.  
Remember the PMIC? In theory, PMIC has to do a warm reset to prevent data/state loss, but this seems to be handled automatically, at least through my tests. If not, you can use PMIC APIs provided by LK/Linux to configure warm reset.  
As debug reset only supports abnormal reset, simply pulling down PS_HOLD by writing 0 won't work, as this is a "normal" one. To trigger an abnormal one, the simplest way is forcing a watchdog bite.  

So to sum up, triggering reset debug requires the following:  
0. Gain access to secure registers, e.g. via EDL peek/poke.(AArch32 and AArch64 states doesn't matter, but EL1 loaders that have XBL_SEC doesn't work)  
1.Enable GCC_RESET_DEBUG. Writing 0x70100 seems to work in this case, try to set more high bits if doesn't work for you.  
2.Write the address you want to jump to TCSR_RESET_DEBUG_SW_ENTRY and set bit[0]. Note that this address should be within certain SoC internal RAM, the region BootROM used for MMU page tables, usually starting from 0x200000.  
3.Set PMIC reset mode to warm reset, e.g. in msm8937 LK this can be done by pm8994_reset_configure(1).  
4.Trigger a watchdog bite by setting a short timeout and intentially let it timeout. This is usually what TZ does when it needs to reboot to crash dump mode.  
You can dig this routine out by searching for function referring to "Fatal Error" string in TZ binary. This is the fatal error handler. Track down into the last function it calls, you should see a while(1) wrapped by a loop. Right before the loop, there's a function called with two parameters. That's exactly the function setting and enabling watchdog. This function will set a bunch of registers in the SoC power manager, which should be quite near the PS_HOLD.  

Note that after getting control again you won't be able to access DDR memory because it's frozen, and we don't know how to get it back. Luckily, there's something that knows how. The debug code is already loaded during normal boot. This piece of code is responsible for a few initialization including DDR. It will eventually jump to TZ in DDR, whose entry point is stored as a static variable in it. You can dump it from 0x220000 and find the variable address.  