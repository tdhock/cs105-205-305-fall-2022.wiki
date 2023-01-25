# FAQ for Module 1

## General Assignment Questions

### How do I get my document into a PDF?
NAU provides free access to Microsoft Word for students and you can export to PDF through Word. [Word To PDF](https://www.computerhope.com/issues/ch000925.htm) [Download Office 365](https://nau.service-now.com/sp?id=kb_article&article=KB0014458)

Google docs also provides PDF export, File menu -> Download -> PDF.

## Getting Started/ Module 1 Quiz Questions

### I am having problems with calculating the necessary percentage to achieve a certain grade.
The issue was probably related to rounding.
Please double check your rounding, 0.136667 means 13.6667% which should be rounded to 13.7%. Please enter % signs as directed by the quiz.

Another issue was when a pocket/phone calculator was used. Such calculators are error prone because it is not easy to double check the numbers you use as input. Instead I recommend using python as a calculator, so you can see the input on the command line and the corresponding output. For example `round(number=(0.6*50/100+0.1*13/50)/0.7*100, ndigits=1)`

## VirtualBox Questions

### How much space should I set up for my VM?
Please checkout the System Requirements set forth by the [Ubuntu Wiki](https://help.ubuntu.com/community/Installation/SystemRequirements)

### Not in a hypervisor partition (HVP = 0) (VERR_NEW_NOT_AVAILABLE) AMD-V is disabled in the BIOS (or by the host OS) (VERR_SVM_DISABLED)
Check out this link for ensuring your BIOS are set correctly: [Setting BIOS in Microsoft](https://support.microsoft.com/en-us/windows/enable-virtualization-on-windows-11-pcs-c5578302-6e43-4b4b-a449-8ced115f58e1)

### Not enough disk space to install Ubuntu on virtual manager
You will need to allocate a larger virtual memory. You will have to delete your existing VM, recreate it with a bigger size, and then repoint it to your ISO file.
 
### “Unsupported hardware architecture detected!” and you are using an M1 Mac
You're correct that VirtualBox will not work on M1 Macs, this has been something the course has struggled with since the release of the M1 models. I think UTM should be a good option, and once you have the setup complete the assignments should be identical from there, we've just tried to get everyone on the same VM platform and OS version to ease our support. Unfortunately I don't know if any of our TA members have an M1 Mac to experiment on and provide support from, but UTM has a guide that has most of the same options as VirtualBox. [UTM Guide](https://mac.getutm.app/guide/) [UTM Video Tutorial](https://youtu.be/MVLbb1aMk24)

If you are stuck in the shell screen on UTM, try the steps outlined in the Troubleshooting - Cannot boot into installer detailed in this link: [UTM Troubleshooting](https://mac.getutm.app/gallery/ubuntu-20-04)

### "end Kernel panic - not syncing: Attempted to kill the idle task! ]--" on Windows 11
Please try increasing the amount of processors, disk space, and memory you've allowed your VM to use. 
You can check this info by opening settings->system

### ubuntu on xorg runs firefox but will not run terminal

Try a different window manager: click the gear icon on the login screen, or do this https://vitux.com/some-common-ubuntu-display-managers-and-how-to-switch-between-them/
or Try installing a different terminal https://linuxhint.com/best_terminal_aternatives_ubuntu/

### ubuntu on xorg runs terminal but will not run firefox

Try a different window manager (click the gear icon on the login screen).
Or try installing a different web browser (chromium, opera, ...)

### If your problems with VirtualBox persist and you are on a Windows machine consider trying Windows Subsystem for Linux as an alternative

[Windows 10 Guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview)

[Windows 11 Guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview) Note: Don't worry about the GUI pieces

### VirtualBox Alternative For Windows
A student suggested using this VM software instead. You'll have to find your own tutorials, but they suggested leaving the settings as default on install

[VMWare Workstation](https://www.vmware.com/products/workstation-player/workstation-player-evaluation.html)

### Other alternatives

If you are on mac, you can probably just use the built in Terminal (nothing to install).

If you are on windows, try [WSL](https://learn.microsoft.com/en-us/windows/wsl/install).

You could probably get the homework done using https://www.cygwin.com/ or https://www.msys2.org/ or https://www.mingw-w64.org/ or https://gitforwindows.org/

If none of those work you can use https://www.putty.org/ to login to linux.ac.nau.edu and run commands there, as explained in module 4 assignment.
