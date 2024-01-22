This is a common issue when you try to dump discs via a remote connection, such as RDP.

By default, Windows is configured to prevent direct access to any storage device, including your optical drive.

To allow direct access to storage devices via remote connection, you need to change the appropriate Group Policy Object (GPO):
1. Open Local Group Policy Editor:
   * Open Run dialog window using <kbd>Win</kbd>+<kbd>R</kbd> (or <kbd>Win</kbd>+<kbd>X</kbd>/right-click on Start button in Task Bar, then `Run`), then type `gpedit.msc`

     ![Run dialog](https://github.com/13xforever/ps3-disc-dumper/assets/36445/ff47f5e5-581b-4286-8607-de69a7efc4b7)

   * Or simply use Start menu to search for `gpedit.msc` or `Edit group policy`

     ![Quick access menu light](https://github.com/13xforever/ps3-disc-dumper/assets/36445/9d191f90-22d6-4c20-a1cd-90c768d7d01b#gh-light-mode-only)![Quick access menu dark](https://github.com/13xforever/ps3-disc-dumper/assets/36445/70f77a99-fd74-4dff-bb84-3032c20c8218#gh-dark-mode-only)
2. Using the object tree on the left side, navigate to `Computer Configuration` > `Administrative Templates` > `System` > `Removable Storage Access`
3. Change `All removable storage: Allow direct access in remote sessions` policy to `Enabled`

   ![Policy](https://github.com/13xforever/ps3-disc-dumper/assets/36445/3afe73d9-1078-43f6-8a91-687b5b59fc36)
