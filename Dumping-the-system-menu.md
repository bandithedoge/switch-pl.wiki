You'll need a dump of the system menu. It's possible to extract a NAND backup made with Hekate or extract the NCA files from a firmware update but we're using an easier and faster method - dumping specific titles.

* Download [Goldleaf](https://github.com/XorTroll/Goldleaf/releases/latest). Version 0.3 introduced the ability to dump titles to NSP files. We'll be using it to dump system menu titles from the NAND.
* Open Goldleaf on your console. Navigate to **Manage console contents** and select **NAND SYSTEM**.
* You will see a list of titles installed to the SYSTEM partition of your console's NAND. **From now on you have to be extremely careful and do only what this guide tells you too. Messing with the internal memory can seriously mess up the console. At least have a working NAND backup to restore if things go wrong.**
* Find the titles you want to extract. Use the [progress.md](https://github.com/bandithedoge/switch-pl/blob/master/progress.md) page as a cheat sheet for titles and their files.
* After finding the right title, press A two times and select **Export**. Unfortunately, you have to do this manually for every title you want to dump.
* Copy the dumped NSP files from `sd:/goldleaf/dump/` to a folder somewhere on your PC.

Proceed to [Extracting the dumps](https://github.com/bandithedoge/switch-pl/wiki/Extracting-the-dumps).