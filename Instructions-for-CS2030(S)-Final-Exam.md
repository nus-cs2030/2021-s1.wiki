**The Exam Protocol has changed.** We will not be using Fedora ISO, nor the PE nodes. Read the new Protocol here:
[https://luminus.nus.edu.sg/download/5122358d-bfd0-4c67-81df-af22d9cc59c8?name=cs2030-exam-protocol.pdf](https://luminus.nus.edu.sg/download/5122358d-bfd0-4c67-81df-af22d9cc59c8?name=cs2030-exam-protocol.pdf)

The protocol below is the old one, left here for archival purpose. Please ignore.

***

**The Final Exam will be held on Mon, 30 Nov 2020, from 5pm to 7pm (Singapore Time).** This will be synchronous, ie. everyone will start and end at the same time (except those who have been granted extra time).

You will use the Fedora-SoC ISO for the Final Exam. This is still the best choice: it is secure, and automates many tasks for students and instructors. For proctoring, you will set up a separate laptop or phone that allows the invigilator to monitor you via Zoom. See [Proctoring Protocol](https://mysoc.nus.edu.sg/academic/e-exam-sop-for-students/#_proctoring_protocol). The Fedora-SOC ISO <u>does not have Zoom</u>, and is only meant to display the exam questions and accept your answers. On this Zoom device, also set up Microsoft Teams as a backup, in case Zoom fails.

This Zoom device also functions as a communication tool with your invigilator. <u>Thus, please enable audio so that you can hear announcements</u>. If you wish to ask questions, use Zoom chat to privately message your invigilator.

**The Fedora-SOC ISO automates the following tasks:**
1. Connects you via VPN to the SOC network, and to your usual PE node.
2. Periodically backs up your files to your PE node (so that in case of hardware/network failure, you may resume your work with minimal loss).
3. Performs screen capture (so you don't have to use ffmpeg or VLC).
4. Displays the exam questions, and allows you to browse Java docs.
5. Allows you to type in your answers into one or more text files, via the editor.
6. Allows you to check the exam time that has elapsed.
7. Uploads all your files and the screen capture video when the exam is over (you need to trigger this manually).
8. Uploads them to a Gmail account for redundancy.
9. Displays a QR code as confirmation of a successful upload (you should take a picture of this QR code, for troubleshooting if necessary).

The Fedora-SOC ISO does not use your webcam, and thus you need to set up a Zoom device for proctoring and for communication. Also, it does not save any files on your laptop; instead, it saves them on your PE node.

# Fedora-SoC Exams

We have created a short video below to go through the downloading and a tour of the Fedora-SoC environment:
[![Fedora SoC Exams](https://i.imgur.com/wLwMLAi.png)](https://www.youtube.com/watch?v=5TswSEwt0x8)

## Exam-V1 Downloads
You have to use the latest version of the Exam ISO, download below.
Please refer to [Creating the Fedora SoC bootable USB Stick](https://github.com/nus-cs2030/2021-s1/wiki/Creating-the-Fedora-SoC-bootable-USB-Stick) if needed.

* [PC Exam-V1](https://drive.google.com/file/d/1umCwbgKgHP2R1lOCHvkaSfWDst89XayZ/view?usp=sharing)
* [MAC Exam-V1](https://drive.google.com/file/d/18JihNlKoekZgXM2GVww2_AjKaoi5NrqV/view?usp=sharing)

## Before the Final Exam
1. Read the [NUS Computing E-Exam Standard Operating Procedure (SOP).](https://mysoc.nus.edu.sg/academic/e-exam-sop-for-students/)
2. Prepare a thumb drive to install the Fedora-SOC ISO.
3. If the Fedora-SOC ISO has problems using your Macbook wifi, please borrow a USB wifi dongle from the School.
4. Obtain all other equipment you may need, such as USB hub, USB Type C adaptor, etc. The School will not provide.
5. **Participate in the Mock Exam on Fri, 20 Nov at 4pm**, which is a "full-dress rehearsal", simulating the actual exam condition. This will take approx 20 mins. You will answer some questions, but they won't count towards your final grade.
6. If you need help to set all these up, please attend a Help Clinic on Wed 18 Nov (exact time to be announced in Luminus).

## On the day of the Final Exam
1. Setup all the necessary equipment and start the Zoom session around 4.30pm. The invigilator will take attendance. You will need to show your Student Card on Zoom.
2. Boot into the Fedora-SOC ISO, adjust the font size, login to VPN, but stop at the step to connect to your PE node. 
3. Your PE node will only open at 5pm, so you cannot connect any earlier. Wait for your invigilator to give you the go-ahead to login.
4. Take the exam.
5. Use Zoom chat to communicate with your invigilator.
6. Listen out for any announcements on Zoom audio.
7. When you have finished, manually trigger the "end-pe" process, which will perform the uploads of your files.
8. Wait for the confirmation QR code. Take a picture of the QR code, for troubleshooting.
9. **If you do not see the QR code, do not power down your laptop!!** It is busy attempting to upload your files, which may take a while due to network congestion. Please be patient.
10. In case of any hardware/network/software failures, immediately inform your invigilator, who will advise you what to do. Do not panic. In case Zoom fails, use Microsoft Teams (on your phone).

# Using Fedora-SOC
This page will explain how to start up the PE on Fedora SoC.

## Important PE Instructions:
1. [Logging in](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#logging-in)
1. [Connecting to the Internet and VPN](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#connecting-to-the-internet-and-vpn)
1. [1 Hour Before the Exam](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#1-hour-before-the-exam)
1. [Beginning the Exam](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#beginning-the-exam)
1. [Viewing the Browser](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#viewing-the-browser)
1. [Checking Internet Connection](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#checking-internet-connection)
1. [Ending the Exam](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#ending-the-exam)

## Miscellaneous Instructions:
1. [Changing Keyboard Layout](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#changing-keyboard-layout)
1. [Splitting Screens](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#splitting-screens)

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

If successful, you are now connected to internet and NUS SoC VPN! Press `Esc` twice to exit nmtui.

The system will then check if the version you are using is the latest version. If you are not using the latest version, you will be asked to download the latest version. If not, it will tell you that you are using the latest version (like below) and you may continue.

![fedora_version_check](https://user-images.githubusercontent.com/65395269/99824974-66360280-2b91-11eb-82e8-49c8a3850c76.png)

### 1 Hour Before the Exam

1 hour before the exam, you will be asked to wait for the exam to start. The current time and time of the exam will be shown (like below).

![fedora_exam_wait](https://user-images.githubusercontent.com/65395269/99825124-954c7400-2b91-11eb-8f76-76352393f8b6.png)

While waiting, ensure that your exam setup is correct as per the instructions (e.g. logging into Zoom and setting up your camera). You are recommended to reach this stage before connecting to Zoom.

### Beginning the Exam
**Only connect to the PE node if the invigilator tells you to do so.** Then, enter your plab account and server `plabXXXX@peYYY`.

![fedora_pe_login](https://user-images.githubusercontent.com/65395269/99825982-b6619480-2b92-11eb-9dff-69ef14eb6006.png)

Then, you will be asked to enter your plab password.

![fedora_plab](https://user-images.githubusercontent.com/65395269/94101262-20471180-fe62-11ea-812d-b58c47b6b413.png)

> After entering your password, the exam will automatically begin.

> DISCLAIMER: Your screen will be recorded during the PE for invigilation purposes.

Upon successful login, you will see the screen below. Your screen will blink once and then show the screen again.

![fedora_help_screen](https://user-images.githubusercontent.com/65395269/99826218-06405b80-2b93-11eb-8bf2-fa64bf264a91.png)
 
You can view these commands again at any time by entering `help-pe`.

### Viewing the Browser
To open the browser, use `see-browser`.

You will be asked if you want to continue to the browser. Enter `y` to continue, or `N` if you change your mind.

![fedora_see_browser](https://user-images.githubusercontent.com/65395269/99826543-7818a500-2b93-11eb-88e6-1fb740a7f496.png)

To refresh the browser page, press `F5`.

To go back to the terminal, press `Esc` or `` ` ``.

For PC users, you can return to the Browser by pressing `Ctrl+ Alt + F2`. Mac users can return to the browser by using `see-browser` or `switch-to-browser`.

The browser will look like this:

![fedora_browser](https://user-images.githubusercontent.com/65395269/99827304-6edc0800-2b94-11eb-9e4c-0df82aee6bf9.png)

#### Viewing the Exam Question
The browser will open on the exam question page where you will be able to view the exam question. You can also return to the question by click on the `Exam Qn` tab at the top of the screen.

![fedora_exam_qn](https://user-images.githubusercontent.com/65395269/99827943-3ee13480-2b95-11eb-93df-f175811749bf.png)

You may still use `elinks` to view the `index.html` file in the terminal.

#### Viewing JavaDocs
To view the Java Documentation, click on the `JavaDocs` tab at the top of the screen.

![fedora_javadocs](https://user-images.githubusercontent.com/65395269/99829837-c760d480-2b97-11eb-811f-4df2126b4fef.png)

#### Asking Questions
If you need to ask the CS2030 Teaching Team any questions regarding the exam, click on the `Ask a Qn` tab at the top of the screen. You will be shown a chat box to communicate with the teaching team.

![fedora_ask_qn](https://user-images.githubusercontent.com/65395269/99828304-be6f0380-2b95-11eb-98d5-bf5b87a0e641.png)

#### Zooming In and Out of the Browser
To zoom in or out of the browser page, you can use the `Zoom +` and `Zoom -` buttons at the top right of the screen to zoom in and zoom out respectively.

![fedora_zoom](https://user-images.githubusercontent.com/65395269/99828653-30474d00-2b96-11eb-92d2-24e8e3f8ebae.png)


### Checking Internet Connection
At any point in time, if you want to check or connect to a network, you can enter `nmtui` to open the blue UI to manage your networks that was used in ["Connecting to the Internet and VPN"](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#connecting-to-the-internet-and-vpn).

### Ending the Exam
When you are done and would like to submit your answers, enter `end-pe` to stop the exam.

You will be asked to confirm if you want to exit. Enter `y` to confirm, enter `N` if you don't want to end yet.

![fedora_end_pe](https://user-images.githubusercontent.com/65395269/99829231-fd518900-2b96-11eb-89f0-c67e5357eaf8.png)

After this point, your home directory will not be accessible and your files will be automatically uploaded for you.

You will receive the message below when the upload is complete.

![fedora_upload](https://user-images.githubusercontent.com/65395269/94101266-21783e80-fe62-11ea-89f2-f785e56403e2.png)

Type and enter `check-submission` to get a QR code for your submission. If you see a QR code, it means your upload was successful.

Take a picture of the QR code like the image below and keep it.

![fedora_qr](https://user-images.githubusercontent.com/65395269/99829511-58837b80-2b97-11eb-9650-cbef67d1d09a.png)

If you do not see a QR code, just wait and ask for help on the Zoom chat.

You may now power off your machine.

Congratulations! You have completed the exam!

### Changing Keyboard Layout

The default keyboard layout may not be correct for your machine. View all available keyboard layouts using the command `localectl list-keymaps | less`

Set your desired keyboard layout using `loadkeys`, referencing the layout from the previous command. 
For example, to set the US keyboard:
```
loadkeys us
```
### Splitting Screens
If you want to split your screen (e.g. to use `elinks` on one side and vim on the other), first enter `tmux`.

You should now see a green bar at the bottom of your screen.

![tmux-begin](https://user-images.githubusercontent.com/65395269/99151413-f37ee000-26d5-11eb-8e58-07074bdf4db9.png)

To split your screen vertically, press `Ctrl + B` (`Control + B` on Mac). Then press the `%` key.

![tmux-vertical](https://user-images.githubusercontent.com/65395269/99151408-f1b51c80-26d5-11eb-9336-a92c8244b5cd.png)

To split your screen horizontally, press `Ctrl + B` (`Control + B` on Mac). Then press the `"` key.

![tmux-horizontal](https://user-images.githubusercontent.com/65395269/99151415-f4b00d00-26d5-11eb-959e-1d255bdc437b.png)

To move between screens, press `Ctrl + B` (`Control + B` on Mac), then press the `Up`, `Down`, `Left` or `Right` key to navigate.

To close a screen, press `Ctrl + B` (`Control + B` on Mac), then press the `X` key. The bar at the bottom will turn orange and ask if you would like to `kill-pane X?`. Then enter `y` to close or `n` if you change your mind.

![tmux-delete](https://user-images.githubusercontent.com/65395269/99151414-f4177680-26d5-11eb-8392-af372b400a08.png)

# Best wishes for your final exam!