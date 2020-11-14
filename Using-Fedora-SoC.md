This page will explain how to start up the PE on Fedora SoC.

## Important PE Instructions:
1. [Logging in](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#logging-in)
1. [Connecting to the Internet and VPN](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#connecting-to-the-internet-and-vpn)
1. [Beginning the PE](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#beginning-the-pe)
1. [Viewing Java Docs](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#viewing-java-docs)
1. [Ending the PE](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#ending-the-pe)

## Miscellaneous Instructions:
1. [Changing Keyboard Layout](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#changing-keyboard-layout)
1. [Splitting screens](https://github.com/nus-cs2030/2021-s1/wiki/Using-Fedora-SoC#splitting-screens)

### Logging in

First, you will be prompted to log in. Log in with `CS2030`.

![fedora_login](https://user-images.githubusercontent.com/65395269/94101256-1e7d4e00-fe62-11ea-8948-7ebdfd929762.png)

Your Fedora SoC version will be shown. Ensure that the version you are using is the latest one found in the [Downloads page](https://github.com/nus-cs2030/2021-s1/wiki/Downloads) before proceeding to the next step. **Problems with previous versions will not be entertained.**

![fedora_version](https://user-images.githubusercontent.com/65395269/96693474-de09e500-13b9-11eb-9bc5-63986c935b05.png)

Next, you need to choose a font size. Test out any integer from 0 - 8 and enter `q` when you are done.

![fedora_font_size](https://user-images.githubusercontent.com/65395269/94101255-1d4c2100-fe62-11ea-8850-df55bc83371c.png)

If you are using a **Mac**, you will be asked to adjust your resolution.

> PC users may skip to entering your NUSNET id.

First, adjust the number of columns such that the `+` is at the right edge of your screen.

![fedora_col_adjust](https://user-images.githubusercontent.com/65395269/99151411-f2e64980-26d5-11eb-9a76-b3356186d119.png)

Then, adjust the number of rows such that the line `Adjust rows resolution (this should be the last line) or 'c' to continue:` is at the bottom edge of your screen.

![fedora_row_adjust](https://user-images.githubusercontent.com/65395269/99151412-f37ee000-26d5-11eb-8ef8-38cd986344b3.png)

> PC users resume here.

Then, you will be asked to enter your NUSNET id `E0XXXXXX` (the 'E' has to be in uppercase).

After entering, you will be asked to double check your NUSNET id, enter `y` if it is correct, and `N` if it is wrong.

![fedora_nusnet](https://user-images.githubusercontent.com/65395269/94101257-1f15e480-fe62-11ea-9af0-12cb28f59372.png)

If you have any issues and you are using a Mac, please report them [here](https://forms.gle/VoVNnxq6hvbbYnq87)

### Connecting to the Internet and VPN

**If you are already connected to the Internet:**

You will asked to enter your password to connect to the VPN. Enter your NUSNET password and press Enter.

![fedora_vpn](https://user-images.githubusercontent.com/65395269/94101269-21783e80-fe62-11ea-8d4c-9fedabbcb863.png)

> DISCLAIMER: Your password will not be recorded, it will be directly uploaded to the authentication server.

**If you are not connected to the Internet:**

You will be asked to connect to the Internet. Press "enter".

Use arrow keys to select Activate a connection and press Enter.

![nmtui_activate](https://user-images.githubusercontent.com/65395269/94101299-289f4c80-fe62-11ea-8935-8973e7eb85ab.png)

You will see a list of available Wi-Fi networks. Select the correct one and press Enter.

![nmtui_select](https://user-images.githubusercontent.com/65395269/94101306-2a691000-fe62-11ea-897b-4477f713abe1.png)

Once connected, there will be an asterisk (*) beside the Wi-Fi network to show that you are connected.

![nmtui_activated](https://user-images.githubusercontent.com/65395269/94101305-29d07980-fe62-11ea-9d7e-09bb3a727a55.png)

Then, scroll down the list until you see the section labelled VPN.

Select NUSSTU-SoC and press Enter.

![nmtui_activate_vpn](https://user-images.githubusercontent.com/65395269/94101302-2937e300-fe62-11ea-970c-ea1289859a20.png)

You will be prompted for a password. Enter your NUSNET password and press Enter.

> DISCLAIMER: Your password will not be recorded, it will be directly uploaded to the authentication server.

![nmtui_vpn_pw](https://user-images.githubusercontent.com/65395269/94101308-2b01a680-fe62-11ea-8477-5dbc68ff4f99.png)

Once connected, there will be an asterisk (*) beside NUSSTU-SoC to show that you are connected.

![nmtui_vpn_done](https://user-images.githubusercontent.com/65395269/94101307-2b01a680-fe62-11ea-91ea-64a791044a8b.png)

If successful, you are now connected to internet and NUS SoC VPN! Press ESC twice to exit nmtui.

### Beginning the PE
You will be asked if you would like to connect to the PE, enter `y` to connect, and `N` otherwise.

![fedora_connect](https://user-images.githubusercontent.com/65395269/95043142-88bdaa80-070e-11eb-9987-50347e08e8c2.png)

You will then be asked to enter your plab account and server `plabXXXX@peYYY`.

Then, you will be asked to enter your plab password.

![fedora_plab](https://user-images.githubusercontent.com/65395269/94101262-20471180-fe62-11ea-812d-b58c47b6b413.png)

> After entering your password, the PE will automatically begin.

> DISCLAIMER: Your screen will be recorded during the PE for invigilation purposes.

Upon successful login, you will see this screen and the PE will have started.

![fedora_pe_start](https://user-images.githubusercontent.com/65395269/94101260-1fae7b00-fe62-11ea-935c-b67c9aa959af.png)

You can view these commands by entering `start-pe`.

### Viewing Java Docs
To open Java Docs, use `see-javadocs`.

You will be asked if you want to continue to Javadocs. Enter `y` to continue, or `N` if you change your mind.

![fedora_see_javadocs](https://user-images.githubusercontent.com/65395269/96212834-39973580-0faa-11eb-8e25-f5bde1108e29.png)

To go back to the command line interface, press Alt + A (PC) or Esc (Mac).

PC users can return to the Java Docs by pressing Alt + A.

To return to Java Docs on Mac, use `see-javadocs` again.

### Ending the PE
When you are done with the PE, enter `end-pe` to stop the PE.

You will be asked to confirm if you want to exit. Enter `y` to confirm, enter `N` if you don't want to end yet.

Your files will then be automatically uploaded for you.

You will receive the message below when the upload is complete.

![fedora_upload](https://user-images.githubusercontent.com/65395269/94101266-21783e80-fe62-11ea-89f2-f785e56403e2.png)

Type and enter `check-submission` to get a QR code for your submission.

Take a picture of the QR code and keep it.

Enter `exit` to exit the ssh. Then you may power off your machine.

Congratulations! You have completed the PE.

### Changing Keyboard Layout

The default keyboard layout may not be correct for your machine. View all available keyboard layouts using the command `localectl list-keymaps | less`

Set your desired keyboard layout using `loadkeys`, referencing the layout from the previous command. 
For example, to set the US keyboard:
```
loadkeys us
```
### Splitting screens
If you want to split your screen (e.g. to use elinks on one side and vim on the other), first enter `tmux`.

You should now see a green bar at the bottom of your screen.

![tmux-begin](https://user-images.githubusercontent.com/65395269/99151413-f37ee000-26d5-11eb-8e58-07074bdf4db9.png)

To split your screen vertically, press `Ctrl + B` (`Control + B` on Mac). Then press the `%` key.

![tmux-vertical](https://user-images.githubusercontent.com/65395269/99151408-f1b51c80-26d5-11eb-9336-a92c8244b5cd.png)

To split your screen horizontally, press `Ctrl + B` (`Control + B` on Mac). Then press the `"` key.

![tmux-horizontal](https://user-images.githubusercontent.com/65395269/99151415-f4b00d00-26d5-11eb-959e-1d255bdc437b.png)

To move between screens, press `Ctrl + B` (`Control + B` on Mac), then press the `Up`, `Down`, `Left` or `Right` key to navigate.

To close a screen, press `Ctrl + B` (`Control + B` on Mac), then press the 'X' key. The bar at the bottom will turn orange and ask if you would like to `kill-pane X?`. Then enter `y` to close or `n` if you change your mind.

![tmux-delete](https://user-images.githubusercontent.com/65395269/99151414-f4177680-26d5-11eb-8392-af372b400a08.png)