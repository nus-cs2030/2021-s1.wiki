# Setting Up Vim
<br>

This only applies to Windows Users. <br/>

You can get the recommended .vimrc file [here](https://github.com/nus-cs2030/2021-s1/blob/master/.vimrc)

If you are a Mac User, you will most likely have Vim pre-installed. <br />

If you wish to have MacVim Installed (similar functionality to gVim), please refer to <a href="https://github.com/nus-cs2030/2021-s1/wiki/Setting-Up-MacVim">here</a>!

1. To download the vim installer, go to the link [here](https://www.vim.org/download.php)

![vimGuide01](https://user-images.githubusercontent.com/42912708/89702138-3b23fc00-d970-11ea-90ad-c595cbb6c446.png)

2. Follow the instructions in the installer.

![vimGuide02](https://user-images.githubusercontent.com/42912708/89702139-3bbc9280-d970-11ea-815f-1250db39fef1.png)

3. To check if you have vim installed, simple type `vim -version` on your terminal.

![vimGuide03](https://user-images.githubusercontent.com/42912708/89702136-395a3880-d970-11ea-8283-52803e8ee152.png)

## Working with .vimrc file

After downloading the `.vimrc` file, 

For **Windows Users** if you have followed the other guides closely in installing Vim, proceed to 

> C:\Users\\[WIN_USERNAME]\AppData\Local\Packages\CanonicalGroupLimited.Ubuntu18.04onWindows_79rhkp1fndgsc\LocalState\rootfs\home\\[UBUNTU_USERNAME]

Alternatively, `Win-Key + R` and type in `%appdata%` (case insensitive), and navigate to the path above.

From there, copy the downloaded `.vimrc` file and place it into the path (image below for reference).

![image](https://user-images.githubusercontent.com/46486515/90246180-98371a80-de66-11ea-9b1c-630983b2f8a6.png)

For **permissions denied** after executing `vim ~/.vimrc` (if you drag and drop the `.vimrc` file from this repository),

Enter command `sudo chmod 777 ~/.vimrc` to give excess full access (Read, Write and Execute).

If you encounter this error, `E488: Trailing characters: nocompatible^M` due to the line endings of Windows and Ubuntu being different **OR** copying and pasting from the `.vimrc` file in this repository into a self-created `.vimrc` file in your Ubuntu system,

![image](https://user-images.githubusercontent.com/46486515/90246285-dcc2b600-de66-11ea-88b5-358187643c18.png)

Proceed to perform these steps (in the Command Line):
1. `vim ~/.vimrc`, press Enter to go into the Vim Editor
2. `:w! ++ff=unix` this command changes the file's (.vimrc) format to `unix`.

[Conversion of File Formats (Stack Overflow)](https://stackoverflow.com/questions/82726/convert-dos-line-endings-to-linux-line-endings-in-vim)