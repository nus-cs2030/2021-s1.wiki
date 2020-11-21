This page will explain how you can install Fedora-SoC on a bootable USB Stick.

> The use of Virtual Machines (VMs) are strictly prohibited. You will not be able to boot using a VM.

Fedora-SoC is bootable from a USB stick. That is, all you need to do to run Fedora-SoC, is to plug in the stick into your computer, boot into that USB, and you're done!

Creating a bootable Fedora-SoC USB stick from Microsoft Windows, Apple's MacOS or any distribution of Linux is very simple. All you need are:

* A USB stick with a minimum capacity of 4GB
* A machine running Windows/MacOS/Linux
* An internet connection
* [The Fedora-SoC ISO image](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#exam-v1-downloads)

Before you begin, **create a backup of the files in your USB stick, as your USB stick will be wiped**.

Refer to the following sections below based on your operating system.

> NOTE: There are existing problems with MacOS, it is recommended to use a Windows PC if you have one.

* [Windows](https://github.com/nus-cs2030/2021-s1/wiki/Creating-the-Fedora-SoC-bootable-USB-Stick#windows)
* [MacOS](https://github.com/nus-cs2030/2021-s1/wiki/Creating-the-Fedora-SoC-bootable-USB-Stick#macos)
* [Linux](https://github.com/nus-cs2030/2021-s1/wiki/Creating-the-Fedora-SoC-bootable-USB-Stick#linux)

## Windows
Refer to the following steps to create a Fedora-SoC USB stick from Windows 7 or later.

### Installing Fedora Media Writer
Fedora Media Writer is "..._an easy way to make bootable USB media to install Fedora_" (source: [Fedora official documentation](https://docs.fedoraproject.org/en-US/fedora/rawhide/install-guide/install/Preparing_for_Installation/))

Open the setup file (that was included in the .zip file you downloaded) and install Fedora Media Writer.

Open Fedora Media Writer.

### Selecting Options
To select the Fedora-SoC ISO file you downloaded previously, click "Custom image".

> Make sure you download the PC version of the ISO

![fmw_win_custom](https://user-images.githubusercontent.com/65395269/96571172-d258e880-12fd-11eb-8770-d0e0ab75e553.png)

Locate and select the appropriate ISO file and click "Open" in the bottom right corner of the window.

![fmw_win_select](https://user-images.githubusercontent.com/65395269/96571185-d38a1580-12fd-11eb-9bf6-58b1a1b20f0b.png)

### Initiating the Write Process
Insert your USB stick into your machine and select that USB stick in the dropdown menu.

All data on your selected USB stick is about to be destroyed. This is a good moment to double check you’ve selected the correct device.

When you’re confident you have selected to correct device, click on the red "Write to Disk" button.

![fmw_win_ready](https://user-images.githubusercontent.com/65395269/96571182-d2f17f00-12fd-11eb-85fe-5f8139519df9.png)

The ISO will now be written to your USB stick, and the progress bar in Fedora Media Writer will give you some indication of where you are in the process.

![fmw_win_writing](https://user-images.githubusercontent.com/65395269/96571163-d127bb80-12fd-11eb-8fcf-c7631c240d4e.png)

When Fedora Media Writer has finished writing the USB stick, the Status bar will be red filled and the word "Finished!" will appear in the center. Select CLOSE to complete the write process. Your USB stick is ready.

![fmw_win_finished](https://user-images.githubusercontent.com/65395269/96571179-d2f17f00-12fd-11eb-841b-f5d40a292fbb.png)

Now, you will need to [boot into the Fedora-SoC ISO using the bootable USB stick you just created.](https://github.com/nus-cs2030/2021-s1/wiki/Booting-Fedora-SoC-from-the-bootable-USB)

## MacOS
Refer to the following steps to create a Fedora-SoC USB stick from MacOS.

### Installing Fedora Media Writer
Fedora Media Writer is "..._an easy way to make bootable USB media to install Fedora_" (source: [Fedora official documentation](https://docs.fedoraproject.org/en-US/fedora/rawhide/install-guide/install/Preparing_for_Installation/))

Open the FedoraMediaWriter-osx-latest.dmg file (that was included in the .zip file you downloaded) and copy the Fedora Media Writer file into your applications folder.

![fmw_application](https://user-images.githubusercontent.com/65395269/94101270-2210d500-fe62-11ea-9bf9-b3ffa325531e.png)

Right-click the Fedora Media Writer application and click "Open".

If you get an error saying "Fedora Media Writer can’t be opened because Apple cannot check it for malicious software.", just proceed to click "Open".

>NOTE: If you double-click on Fedora Media Writer, the "Open" button will not appear.

### Selecting Options
To select the Fedora-SoC ISO file you downloaded previously, click "Custom image".

> Make sure you download the Mac version of the ISO

![fmw_first](https://user-images.githubusercontent.com/65395269/94101275-23420200-fe62-11ea-8adb-e063def737e8.png)

Locate and select the appropriate ISO file and click "Open" in the top right corner of the window.

![fmw_select_iso](https://user-images.githubusercontent.com/65395269/94101279-23da9880-fe62-11ea-80ff-4b60db49e2eb.png)

### Initiating the Write Process
Insert your USB stick into your machine and select that USB stick in the dropdown menu.

All data on your selected USB stick is about to be destroyed. This is a good moment to double check you’ve selected the correct device.

When you’re confident you have selected to correct device, click on the red "Write to Disk" button.

![fmw_ready](https://user-images.githubusercontent.com/65395269/94101278-23da9880-fe62-11ea-9762-06e59a2c9537.png)

The ISO will now be written to your USB stick, and the progress bar in Fedora Media Writer will give you some indication of where you are in the process.

![fmw_writing](https://user-images.githubusercontent.com/65395269/94101280-24732f00-fe62-11ea-9236-510450714eb4.png)

When Fedora Media Writer has finished writing the USB stick, the Status bar will be red filled and the word "Finished!" will appear in the center. Select CLOSE to complete the write process. Your USB stick is ready.

![fmw_finished](https://user-images.githubusercontent.com/65395269/94101272-22a96b80-fe62-11ea-8b33-2e7ec96bba23.png)

Now, you will need to [boot into the Fedora-SoC ISO using the bootable USB stick you just created.](https://github.com/nus-cs2030/2021-s1/wiki/Booting-Fedora-SoC-from-the-bootable-USB)

## Linux
Refer to the following steps to create a Fedora-SoC USB stick from a Linux distribution.

### Installing Flatpak

Setup Flatpak on your Linux system [Flatpak documentation page](https://flatpak.org/setup/).

Open your terminal and run the command `sudo mediawriter`

// Insert screenshot of running mediawriter

### Selecting Options
To select the Fedora-SoC ISO file you downloaded previously, click "Custom image".

![fmw_first](https://user-images.githubusercontent.com/65395269/94101275-23420200-fe62-11ea-8adb-e063def737e8.png)

Locate and select the appropriate ISO file and click "Open".

// insert linux select ISO

### Initiating the Write Process
Insert your USB stick into your machine and select that USB stick in the dropdown menu.

All data on your selected USB stick is about to be destroyed. This is a good moment to double check you’ve selected the correct device.

When you’re confident you have selected to correct device, click on the red "Write to Disk" button.

![fmw_ready](https://user-images.githubusercontent.com/65395269/94101278-23da9880-fe62-11ea-9762-06e59a2c9537.png)

The ISO will now be written to your USB stick, and the progress bar in Fedora Media Writer will give you some indication of where you are in the process.

![fmw_writing](https://user-images.githubusercontent.com/65395269/94101280-24732f00-fe62-11ea-9236-510450714eb4.png)

When Fedora Media Writer has finished writing the USB stick, the Status bar will be red filled and the word "Finished!" will appear in the center. Select CLOSE to complete the write process. Your USB stick is ready.

![fmw_finished](https://user-images.githubusercontent.com/65395269/94101272-22a96b80-fe62-11ea-8b33-2e7ec96bba23.png)

Now, you will need to boot into the Fedora-SoC ISO using the bootable USB stick you just created.