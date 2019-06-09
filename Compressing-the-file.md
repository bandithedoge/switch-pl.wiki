When you're done translating your file, it's time to test it on the console.

* Download [Uwizard](https://www.dropbox.com/s/mww92a0iouxupjq/Uwizard.zip?dl=0) and extract the zip somewhere on your PC.
* Run `Uwizard.exe`.
* Navigate to **Archive Manager** and click on **Compress SZS**.
* Select your translated MSBT file.
* Select where you want to save the compressed SZS file. It must have the same file name as the original compressed SZS (`file.msbt.szs`).
* Insert the console's microSD card to your computer or connect to it with FTP.
* Create a `titles` folder in your CFW's folder (`atmosphere`, `reinx` or `sxos`)
* In the `titles` folder, create a folder named after the TitleID of the title your file comes from.
  * Again, use [progress.md](https://github.com/bandithedoge/switch-pl/blob/master/progress.md) as a cheat sheet
* In the folder named after the TitleID, create an empty file called `fsmitm.flag` and a `romfs` folder.
* In the `romfs` folder, create a `message` folder.
* In the message folder, create a folder named after the language you're translating to and put the SZS files there.
  * Your folder structure should look something like this: `sd:/atmosphere/titles/0100000000001000/romfs/message/EUen/`
* Put the microSD card back into the console or disconnect from the FTP server.
* Reboot your console and launch your CFW.
* The strings should be translated. Congratulations! You can share the translated SZS files online.