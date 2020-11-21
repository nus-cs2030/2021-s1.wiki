This page will explain how you can boot Fedora-SoC from the bootable USB Stick you have created.

Refer to the following sections below based on your operating system.
* [PC](https://github.com/nus-cs2030/2021-s1/wiki/Booting-Fedora-SoC-from-the-bootable-USB#pc)
* [Mac](https://github.com/nus-cs2030/2021-s1/wiki/Booting-Fedora-SoC-from-the-bootable-USB#mac)

## PC
Refer to the following steps to boot Fedora SoC from the bootable USB stick on Windows 7 or later.

### Booting from the bootable USB stick
Insert your bootable USB stick into your machine.

Go to the power menu. While holding down the "Shift" key, click "Restart". 

![shift_while_restart](https://user-images.githubusercontent.com/65395269/94101326-305ef100-fe62-11ea-9fba-ff4c0ae0e120.png)

Hold the "Shift" key until you see the UEFI boot menu then select **Use a device**

![use_a_device](https://user-images.githubusercontent.com/65395269/94101332-31901e00-fe62-11ea-93d4-e67012d94cd5.png)

Choose the USB stick to load Fedora SoC.

![select_usb_uefi](https://user-images.githubusercontent.com/65395269/94101325-2fc65a80-fe62-11ea-9d2a-77095f8eba2c.png)

### Booting Fedora SoC

If you are booting into this ISO for the first time, use the arrow keys to select "Test this media & start Fedora Soc". If not select "Start Fedora Soc".

>If you do not see "Test this media & start Fedora Soc", select "Troubleshooting" then select "Test this media & start Fedora Soc".

![start_fedora_soc](https://user-images.githubusercontent.com/65395269/96212846-41ef7080-0faa-11eb-80fa-2063f4698739.png)

If you selected "Test this media & start Fedora Soc", your machine will run a test to ensure that the ISO is correct. Once it passes the test, your machine will start booting into Fedora SoC.

If you selected "Start Fedora Soc", your machine will start booting into Fedora SoC.

>If you see a light grey screen after booting, simply press any alphabet key.

And you've successfully booted into Fedora SoC!

Now, follow [this guide](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#using-fedora-soc) to start up Fedora SoC.

## Mac
Refer to the following steps to boot Fedora SoC from the bootable USB stick on a Mac.

### Configuring startup security settings
Power off your machine.

Turn on your Mac, then press and hold Command (⌘)-R immediately after you see the Apple logo. Hold Command (⌘)-R until a progress bar appears under the Apple logo.

This will cause your Mac to start up from macOS Recovery.

![mac_recovery](https://user-images.githubusercontent.com/65395269/94101281-250bc580-fe62-11ea-8fa7-4a18823efd9c.png)

When the macOS Utilities window opens, choose Utilities > Startup Security Utility from the menu bar.

![mac_utility_menu](https://user-images.githubusercontent.com/65395269/94101289-263cf280-fe62-11ea-93fc-070ad0bb38d6.png)

When you're asked to authenticate, click "Enter macOS Password", then choose an administrator account and enter its password.

Under the Secure Boot section, **check the "No Security" option**.

Under the External Boot section, **check the "Allowing booting from external media" option**.

![mac_security](https://user-images.githubusercontent.com/65395269/94101283-250bc580-fe62-11ea-8b63-9670d39a4e64.png)

Once done, close Startup Security Utility. 

### Booting from the bootable USB
Insert your bootable USB stick into your machine.

Restart your machine and immediately press and hold the Option key until the Startup Manager window appears. (**Note:** Startup Disk does not work.)

Select the **right-most drive, not Fedora Media**. 

![mac_startup_manager](https://user-images.githubusercontent.com/65395269/94101287-25a45c00-fe62-11ea-8816-d110ba6ce68f.png)

### Booting Fedora SoC

If you are booting into this ISO for the first time, use the arrow keys to select "Test this media & start Fedora Soc". If not select "Start Fedora Soc".

>If you do not see "Test this media & start Fedora Soc", select "Troubleshooting" then select "Test this media & start Fedora Soc".

![start_fedora_soc](https://user-images.githubusercontent.com/65395269/96212846-41ef7080-0faa-11eb-80fa-2063f4698739.png)

If you selected "Test this media & start Fedora Soc", your machine will run a test to ensure that the ISO is correct. Once it passes the test, your machine will start booting into Fedora SoC.

If you selected "Start Fedora Soc", your machine will start booting into Fedora SoC.

>If you see a light grey screen after booting, simply press any alphabet key.

And you've successfully booted into Fedora SoC!

Now, follow [this guide](https://github.com/nus-cs2030/2021-s1/wiki/Instructions-for-CS2030%28S%29-Final-Exam#using-fedora-soc) to start up Fedora SoC.