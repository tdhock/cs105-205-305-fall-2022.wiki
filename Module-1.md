# FAQ for Module 1

## 

## VirtualBox Questions
 
### “Unsupported hardware architecture detected!” and you are using an M1 Mac
You're correct that VirtualBox will not work on M1 Macs, this has been something the course has struggled with since the release of the M1 models. I think UTM should be a good option, and once you have the setup complete the assignments should be identical from there, we've just tried to get everyone on the same VM platform and OS version to ease our support. Unfortunately I don't know if any of our TA members have an M1 Mac to experiment on and provide support from, but UTM has a guide that has most of the same options as VirtualBox. [UTM Guide](https://mac.getutm.app/guide/)

### "end Kernel panic - not syncing: Attempted to kill the idle task! ]--" on Windows 11
Please try increasing the amount of processors you've allowed your VM to use. You can check this info by opening settings->system->processor

### If your problems with VirtualBox persist and you are on a Windows machine consider trying Windows Subsystem for Linux as an alternative
[Windows 10 Guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-10#1-overview)

[Windows 11 Guide](https://ubuntu.com/tutorials/install-ubuntu-on-wsl2-on-windows-11-with-gui-support#1-overview)