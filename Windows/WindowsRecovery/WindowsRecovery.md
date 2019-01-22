# Windows Recovery Notes

* [How to create a recovery disk](#how-to-create-a-recovery-disk)
* [How to recover a system](#how-to-recover-a-system)


## How to create a recovery disk

To create a Windows recovery disk, start by opening the control panel. Press the
Windows key, type "Control Panel", and press the Enter key.

[[OpenControlPanel.gif|Open Control Panel]]

Click "Save backup copies of your files with File History".

[[SelectBackup.gif|Select Backup]]

Click "Recovery".

[[SelectRecovery.gif|Select Recovery]]

Click "Create a recovery drive".

[[SelectCreateRecovery.gif|Select Create Recovery]]

You will be asked to allow the "Recovery Media Creator" app to make changes.
This is required in order to write to the recovery drive. Click "Yes".

[[AllowRecoveryCreation.gif|Allow Recovery Creation]]

Check "Back up system files to the recovery drive" and click "Next" to start
creating the recovery image.

[[StartRecoveryCreation.gif|Start Recovery Creation]]

The app will start creating the recovery image.

[[CreatingRecoveryImage.gif|Creating Recovery Image]]

Select the drive to use as the recovery drive and click "Next".

[[SelectRecoveryDrive.gif|Select Recovery Drive]]

Confirm the recovery drive and click "Create".

[[ConfirmRecoveryDrive.gif|Confirm Recovery Drive]]

The app will start writing to the recovery drive.

[[CreatingRecoveryDrive.gif|Creating Recovery Drive]]

The recovery drive is now ready. Click "Finish".

[[RecoveryCreationComplete.gif|Recovery Creation Complete]]


## How to recover a system

To recover the system, reboot and enter the boot menu by pressing F12.

[[SelectBootMenu.gif|Select Boot Menu]]

[[EnteringBootMenu1.gif|Entering Boot Menu 1]]

[[EnteringBootMenu2.gif|Entering Boot Menu 2]]

Select the recovery boot device. In this example, it's the USB drive.

[[SelectBootDevice.gif|Select Boot Device]]

Select the language.

[[SelectLanguage.gif|Select Language]]

Select the keyboard layout.

[[SelectLayout.gif|Select Layout]]

Select "Troubleshoot".

[[SelectTroubleshoot.gif|Select Troubleshoot]]

Select "Recover from a drive".

[[SelectRecover.gif|Select Recover]]

Select "Fully clean the drive".

[[SelectFullClean.gif|Select Full Clean]]

The recovery process will then get ready.

[[GettingRecoveryReady.gif|Getting Recovery Ready]]

Click "Recover" to start the recovery process.

[[StartRecovery.gif|Start Recovery]]

The recovery process will reboot the system.

[[RecoveryResetting.gif|Recovery Resetting]]

The recovery process will then start.

[[Recovering.gif|Recovering]]

As part of the recovery process, all encryption keys will be erased from the
TPM. Press F9.

[[ClearTPM.gif|Clear TPM]]

The system will restart and then install Windows.

[[InstallingWindows.gif|Installing Windows]]

When Windows installation is complete, the Windows setup will be presented.

[[WindowsSetup.gif|Windows Setup]]

