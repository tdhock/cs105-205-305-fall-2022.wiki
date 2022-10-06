FAQ for CS205 Module 6: customizing your editor 

### Error (auto-save): Auto-saving .emacs: Opening output file: Permission denied, c:/Program Files/Emacs/#.emacs#
You are trying to save a file to a directory you don't have permission to write to. The solution is to write to your home directory `~/.emacs`

### Get `no match` when trying to install package in Emacs
1. Make sure you have run M-x package-list-packages first
2. Make sure you don't have any typos in the package name

### Wrong type argument: stringp, nil
Double check your file path to where miniconda was installed on your machine. Ensure you have only forward slashes in your path (/).

### `conda: command not found`
You need to either: 
1. Ensure conda has been properly added to your path [Add conda to your path](https://www.geeksforgeeks.org/how-to-setup-anaconda-path-to-environment-variable/)
2. One Anaconda command prompt that was installed with Miniconda
* On Windows hit the Windows key and search Anaconda command prompt
* On Mac click Launchpad and select Anaconda Navigator. Or use Cmd+Space to open Spotlight Search and type “Navigator” to open the program.
