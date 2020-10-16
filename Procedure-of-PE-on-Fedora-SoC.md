This page will explain how to start up the PE on Fedora SoC.

## Contents:
1. [Logging in](https://github.com/nus-cs2030/2021-s1/wiki/Procedure-of-PE-on-Fedora-SoC#logging-in)
2. [Connecting to the Internet and VPN](https://github.com/nus-cs2030/2021-s1/wiki/Procedure-of-PE-on-Fedora-SoC#connecting-to-the-internet-and-vpn)
3. [Beginning the PE](https://github.com/nus-cs2030/2021-s1/wiki/Procedure-of-PE-on-Fedora-SoC#beginning-the-pe)
4. [Viewing Java Docs](https://github.com/nus-cs2030/2021-s1/wiki/Procedure-of-PE-on-Fedora-SoC#viewing-java-docs)
5. [Ending the PE](https://github.com/nus-cs2030/2021-s1/wiki/Procedure-of-PE-on-Fedora-SoC#ending-the-pe)

### Logging in

First, you will be prompted to log in. Log in with `CS2030`.

![fedora_login](https://user-images.githubusercontent.com/65395269/94101256-1e7d4e00-fe62-11ea-8948-7ebdfd929762.png)

Next, you need to choose a font size. Test out any integer from 0 - 8 and enter `q` when you are done.

![fedora_font_size](https://user-images.githubusercontent.com/65395269/94101255-1d4c2100-fe62-11ea-8850-df55bc83371c.png)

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
To open Java Docs for the first time, use `see-javadocs`.

To go back to the command line interface, press Ctrl + A (PC) or Option + A (Mac).

To return to the Java Docs, press Ctrl + A (PC) or Option + A (Mac).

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
