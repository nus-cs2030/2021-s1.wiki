This page will explain how to start up the PE on Fedora SoC.

### Logging in

First, you will be prompted to log in. Log in with `CS2030`.

![](images/fedora_login.png)

Next, you need to choose a font size. Test out any integer from 0 - 8 and enter `q` when you are done.

// insert screenshot of choosing font size

Then, you will be asked to enter your NUSNET id `E0XXXXXX` (the 'E' has to be in uppercase).

After entering, you will be asked to double check your NUSNET id, enter `y` if it is correct, and `N` if it is wrong.

// insert screenshot of double check

If you have any issues and you are using a Mac, please report them [here](https://forms.gle/VoVNnxq6hvbbYnq87)

### Connecting to the Internet and VPN

**If you are already connected to the Internet:**

You will asked to enter your password to connect to the VPN. Enter your NUSNET password and press Enter.

> DISCLAIMER: Your password will not be recorded, it will be directly uploaded to the authentication server.

**If you are not connected to the Internet:**

You will be asked to connect to the Internet. Press "enter".

Use arrow keys to select Activate a connection and press Enter.

![](images/nmtui_activate.png)

You will see a list of available Wi-Fi networks. Select the correct one and press Enter.

![](images/nmtui_select.png)

Once connected, there will be an asterisk (*) beside the Wi-Fi network to show that you are connected.

![](images/nmtui_activated.png)

Then, scroll down the list until you see the section labelled VPN.

Select NUSSTU-SoC and press Enter.

![](images/nmtui_activate_vpn.png)

You will be prompted for a password. Enter your NUSNET password and press Enter.

> DISCLAIMER: Your password will not be recorded, it will be directly uploaded to the authentication server.

![](images/nmtui_vpn_pw.png)

Once connected, there will be an asterisk (*) beside NUSSTU-SoC to show that you are connected.

![](images/nmtui_vpn_done.png)

If successful, you are now connected to internet and NUS SoC VPN! Press ESC twice to exit nmtui.

### Beginning the PE
You will then be asked to enter your plab account and server `plabXXXX@peYYY`.

// insert screenshot of plab account

Then, you will be asked to enter your plab password.

// insert screenshot of plab pw

> After entering your password, the PE will automatically begin.

> DISCLAIMER: Your screen will be recorded during the PE for invigilation purposes.

### Ending the PE
When you are done with the PE, enter `end-pe` to stop the PE.

You will be asked to confirm if you want to exit. Enter `y` to confirm, enter `N` if you don't want to end yet.

Your files will then be automatically uploaded for you.

You will receive the message below when the upload is complete.

// insert upload complete screenshot

You can use `check-submission` to get a QR code for your submission.

// insert qr code screenshot

Enter `exit` to exit the ssh. Then you may power off your machine.

Congratulations! You have completed the PE.
