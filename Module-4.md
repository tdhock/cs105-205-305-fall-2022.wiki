# NAU VPN on ubuntu

Contrary to what NAU ITS says, it is not necessary to install Cisco AnyConnect software on ubuntu. Instead, follow the instructions below.

## Configure NAU VPN (only do once per computer)

First, Open a terminal in the virtual machine and run the following command to install the openconnect VPN client.

```
sudo apt-get install openconnect network-manager-openconnect network-manager-openconnect-gnome
```

Then restart your Ubuntu VM.

Then, go to Settings -> Network -> VPN, then click the + sign to add a new VPN as shown in the screenshot below,
![add-new-vpn](https://user-images.githubusercontent.com/932850/190747301-78aa62db-325d-453e-a0eb-c6831cf47884.png)

Then click on Cisco AnyConnect (or OpenConnect) and input gateway=vpn.nau.edu, then click the green Add button in the upper right of the window, as shown in the screenshot below,
![NAU-VPN-settings](https://user-images.githubusercontent.com/932850/190750596-860ec5bd-1419-4e55-9bda-38b995ce7bc2.png)


## Connect to NAU VPN (do once per session/restart)

There are two ways to bring up the VPN connection dialog where you need to input two passwords,

* Settings -> Network -> VPN -> click NAU VPN OFF switch (to turn it on).
* Upper right menu -> VPN Off -> Connect.

![Screenshot_2022-09-16_14-14-30](https://user-images.githubusercontent.com/932850/190757035-0607e6f9-453c-40e9-909f-61e6689238a7.png)

The VPN connection dialog should then pop up look like below

![connection-dialog](https://user-images.githubusercontent.com/932850/190761208-17f29c3e-5260-4430-a3c8-b1209cc36934.png)

* Username: your NAU username, like abc123.
* First Password: your NAU password.
* Second Password: passcode from NAU Duo phone app (or hardware dongle).

Then click login and you should be connected to the NAU VPN. You can check by doing the following.

* In Settings -> Network -> VPN It should say ON.
* In a terminal you should get a response from dantooine.ac.nau.edu if you run the command "ping linux.ac.nau.edu"
* There should be a lock icon in the upper right of menu bar(see pointer in screenshot below), along with "Turn Off" next to NAU/VPN Settings in the upper right menu.

![VPN-connected](https://user-images.githubusercontent.com/932850/190770887-e5d3bc64-af0e-41ae-a3de-ccf15b36143f.png)

# Fixing access denied

The easiest way to fix "access denied" is to login to one of the windows computers on campus, and then try to use ssh again.

## specify your username

if it says something like root@linux.ac.nau.edu: access denied, then that means it is trying to connect as the root (admin) user, so you need to specify that you want to connect using your NAU ID. try ssh abc123@linux.ac.nau.edu

## If you can't come on campus to login to a windows machine

If you can't make it to campus, you can access a Windows system remotely at https://apps.nau.edu/.  
Just start up one of the "Full Desktop" environments at the bottom of that page.

## Can't connect to linux server even though on campus

You need to use NAU wifi (not NAU guest).

## Steps remote student Jeremy Yamada took to access the server

Try following these instructions if you are fully remote, or can't login to a windows computer on campus for some other reason.

1. log in to Ubuntu and open Firefox or whatever browser you have installed and go to [nau.edu/software](http://nau.edu/software)
2. Download linux version and then follow the linux installation steps here. https://nau.service-now.com/sp?id=kb_article&article=KB0013128
3. Find Cisco on your linux distro and then open it and log in with your user name and password. For 2nd password type push and your DUO verification will go to your phone or whatever device you have enabled.
4. Start assignment. He changed his hostname to match his NAU username but that may have been unnecessary. 

## Other Work-arounds

if you are not able to log in to linux.ac.nau.edu
- Use monsoon.hpc.nau.edu instead of linux.ac.nau.edu by first asking for an account using this form, https://onbase.nau.edu/AppNet/UnityForm.aspx?key=UFKey and put 
  - "CS105" for What projects you plan to utilize the HPC resource for? 
  - "Toby Hocking" for sponsor.