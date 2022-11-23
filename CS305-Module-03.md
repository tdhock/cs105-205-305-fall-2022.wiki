# CS305 Module 03 FAQ

## Permission denied when trying to ssh into your instance
1. Ensure you are using the `ubuntu` hostname
2. Ensure you are using the Public IP4 address. NOTE: If you stop and start your instance this address may change
3. Make sure you have run `chmod 400 <path to your file>/ec2-new-key.pem` NOTE: Make sure you only change the permissions to the pem file, not the whole .ssh directory
4. Make sure you have the correct ssh command/the path your ssh key is correct. `ssh -i <path_to_your_file>/ec2-new-key.pem ubuntu@<your_public IP4_address>`. NOTE: One way to check if you have the correct path is to run `ls <path_to_your_file>`. If you do not see you pem file listed, your path is not correct.
5. If all else fails try recreating your instance and/or key file

## How do I copy the new `index.html` file to my instance
The easiest way to do this is to first use scp or rsync to copy the file to your EC2 instance, then copy into the root. See steps below.
1. From your local machine, copy the file to the instance home directory `scp -i <path to your file>/ec2-new-key.pem <path to downloaded file>/index.html ubuntu@<your public IP>:~`
2. From your EC2 instance, copy the file into the root. `sudo cp ~/index.html /var/www/html/index.html`

## `Failed to start httpd.service`
You have an outdated version of the assignment document. Please head to BBLearn to download the updated one. The instructions are very similar up to the introduction of httpd, we will use `apache2` instead
