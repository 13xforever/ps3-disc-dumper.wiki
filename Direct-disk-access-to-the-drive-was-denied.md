# Check if you have other programs open

Many programs require direct disc access, such as video and audio rippers, as well as device filters. Examples may include (but not limited to) MakeMKV, various SlySoft, Redfox, and DVDFab software, disc cloning and emulation software, etc.

Usually only one program can have direct disc access at a time, so make sure you do not have anything else running in the background.

# When you try to dump discs via a remote connection, such as RDP

By default, Windows is configured to prevent direct access to any storage device, including your optical drive.

To allow direct access to storage devices via remote connection, you need to change [the appropriate Group Policy Object](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-admx-removablestorage#removable_remote_allow_access) (GPO):
1. Open Local Group Policy Editor:
   * Open Run dialog window using <kbd>Win</kbd>+<kbd>R</kbd> (or <kbd>Win</kbd>+<kbd>X</kbd>/right-click on Start button in Task Bar, then `Run`), then type `gpedit.msc`

     <picture>
       <source media="(prefers-color-scheme: dark)" srcset="https://github.com/13xforever/ps3-disc-dumper/assets/36445/70f77a99-fd74-4dff-bb84-3032c20c8218">
       <source media="(prefers-color-scheme: light)" srcset="https://github.com/13xforever/ps3-disc-dumper/assets/36445/9d191f90-22d6-4c20-a1cd-90c768d7d01b">
       <img alt="Quick access menu" src="https://github.com/13xforever/ps3-disc-dumper/assets/36445/70f77a99-fd74-4dff-bb84-3032c20c8218">
     </picture>

     ![Run dialog](https://github.com/13xforever/ps3-disc-dumper/assets/36445/ff47f5e5-581b-4286-8607-de69a7efc4b7)

   * Or simply use Start menu to search for `gpedit.msc` or `Edit group policy`

2. Using the object tree on the left side, navigate to `Computer Configuration` > `Administrative Templates` > `System` > `Removable Storage Access`
3. Change `All Removable Storage: Allow direct access in remote sessions` policy to `Enabled`

   ![Policy](https://github.com/13xforever/ps3-disc-dumper/assets/36445/3afe73d9-1078-43f6-8a91-687b5b59fc36)

# Linux-specific issues
Some distributions deny direct device access, and you have to manually add your user account to appropriate group to get it
1. Check permissions on `/dev/sr*` devices
   ```plain
   myuser@mypc:~$ ls -l /dev/sr*
   brw-rw----+ 1 root cdrom 11, 0 Feb  2 21:54 /dev/sr0
   ```
   where `cdrom` group is assigned for optical media access
2. Add your user to the appropriate group, then reboot (logging out may or may not be sufficient)
   ```plain
   myuser@mypc:~$ sudo usermod -a -G cdrom myuser
   ```
3. Check that your user is in fact present in the group
   ```plain
   myuser@mypc:~$ groups
   myuser wheel cdrom
   ```
   
