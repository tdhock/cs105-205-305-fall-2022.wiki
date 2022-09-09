# FAQ for Module 2
IMPORTANT: For all of the module assignments please remember Google is you friend! If you are encountering an issue with one of the tools, chances are someone else has too. We cannot provide documentation for every single error every student might run into and learning to troubleshoot issues as they come up is a very import skill to learn. The problem arises when you take code from Google and claim it as your own.

## WSL Questions

### How do I move files downloaded to my PC to WSL?
1. Open File Explorer and navigate to where you downloaded [cs105_module02_material.tgz](https://bblearn.nau.edu/bbcswebdav/pid-11853115-dt-content-rid-214860475_1/xid-214860475_1)
2. Open your WSL terminal
3. Run command `explorer.exe .` on your Ubuntu terminal
4. Drag and drop your `.tgz` file from where you downloaded to the file explorer tab that Ubuntu opened
5. Run the `ls` command to confirm your file copied properly

### How do I only select certain columns?
You will need to utilize the `cut` command. The `cut` command takes 2 flags, `-f` and `-d`. The `-f` command is followed by a comma-separated list of column positions (ex. 1,2,3) as opposed to column names (ex. Name, Type_1). The `-d` command takes a single character to tell `cut` what separates each column from the next.