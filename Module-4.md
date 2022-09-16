# setup NAU VPN on ubuntu

First, go to Settings -> Network -> VPN, then click the + sign to add a new VPN as shown in the screenshot below,
![add-new-vpn](https://user-images.githubusercontent.com/932850/190747301-78aa62db-325d-453e-a0eb-c6831cf47884.png)

Then click on Cisco AnyConnect and input the following information,
![NAU-VPN-settings](https://user-images.githubusercontent.com/932850/190747486-8ec527da-a41f-4f2d-8906-622cdb7b4599.png)


# Fixing access denied

The easiest way to fix "access denied" is to login to one of the windows computers on campus, and then try to use ssh again.

## specify your username

if it says something like root@linux.ac.nau.edu: access denied, then that means it is trying to connect as the root (admin) user, so you need to specify that you want to connect using your NAU ID. try ssh abc123@linux.ac.nau.edu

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