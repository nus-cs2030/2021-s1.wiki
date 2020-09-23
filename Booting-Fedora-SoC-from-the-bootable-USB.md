This page will explain how you can boot Fedora-SoC from the bootable USB Stick you have created.

Refer to the following sections below based on your operating system.
* [PC](https://github.com/eric-vader/Fedora-SoC/wiki/Booting-Fedora-SoC-from-the-bootable-USB#pc)
* [Mac](https://github.com/eric-vader/Fedora-SoC/wiki/Booting-Fedora-SoC-from-the-bootable-USB#mac)

## PC
Refer to the following steps to boot Fedora SoC from the bootable USB stick on Windows 7 or later.

### Booting from the bootable USB stick
Insert your bootable USB stick into your machine.

Go to the power menu. While holding down the "Shift" key, click "Restart". 

![](images/shift_while_restart.png)

Hold the "Shift" key until you see the UEFI boot menu then select **Use a device**

![](images/use_a_device.png)

Choose the USB stick to load Fedora SoC.

![](images/select_usb_uefi.png)

### Booting Fedora SoC

Use the arrow keys to select "Start Fedora Soc".

![](images/start_fedora_soc.png)

And you've successfully booted into Fedora SoC!

Now, follow [this guide](https://github.com/eric-vader/Fedora-SoC/wiki/Connecting-to-Internet-using-nmtui) to start up the PE on Fedora SoC.

## Mac
Refer to the following steps to boot Fedora SoC from the bootable USB stick on a Mac.

### Configuring startup security settings
Power off your machine.

Turn on your Mac, then press and hold Command (⌘)-R immediately after you see the Apple logo. Hold Command (⌘)-R until a progress bar appears under the Apple logo.

This will cause your Mac to start up from macOS Recovery.

![](images/mac_recovery.png)

When the macOS Utilities window opens, choose Utilities > Startup Security Utility from the menu bar.

![](images/mac_utility_menu.png)

When you're asked to authenticate, click "Enter macOS Password", then choose an administrator account and enter its password.

Under the Secure Boot section, **check the "No Security" option**.

Under the External Boot section, **check the "Allowing booting from external media" option**.

![](images/mac_security.png)

Once done, close Startup Security Utility. 

### Booting from the bootable USB
Insert your bootable USB stick into your machine.

Restart your machine and immediately press and hold the Option key until the Startup Manager window appears. (**Note:** Startup Disk does not work.)

Select the **right-most drive, not Fedora Media**. 

![](images/mac_startup_manager.png)

### Booting Fedora SoC

Use the arrow keys to select "Start Fedora Soc".

![](images/start_fedora_soc.png)

And you've successfully booted into Fedora SoC!

Now, follow [this guide](https://github.com/eric-vader/Fedora-SoC/wiki/Connecting-to-Internet-using-nmtui) to start up the PE on Fedora SoC.