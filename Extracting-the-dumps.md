System menu dumps are pretty useless by themselves. We need a way to extract them.

* Download [this](https://gbatemp.net/attachments/xci_nca_nsp_v2-rar.142743/) and extract the zip file somewhere on your PC.
* Drag and drop the NSP file on the creatively named `Drag_XCI_NCA_NSP_HERE.bat`.
* When prompted, enter 1 for extracting the file.
* Go to the `nspDecrypted` folder. You'll find 2 NCA files. Rename the larger file to something that lets you recognize it, like the TitleID (name of the title)
* Copy the larger NCA to a folder where `prod.keys` is located.
* Repeat the process for every NSP file.
* Download [hactool](https://github.com/SciresM/hactool/releases/latest).
* Extract the zip file you just downloaded to the same folder where your `prod.keys` and NCAs are located.
* Open a command line and `cd` to that folder.
* Type in `hactool -k prod.keys --romfsdir=romfs XXXXXXXXXXXXXXXX.nca`, where `XXXXXXXXXXXXXXXX.nca` is the name of the NCA file you want to extract.
* A new folder called `romfs` will be created. The NCA file's contents will be extracted there.
* Navigate to `romfs/message/<language>/` and copy the SZS files to another directory. Replace `<language>` with the language you want to replace. In this case, we'll be replacing EUen.
* Delete the `romfs` folder and repeat the process for every NCA file.
* Download [SARC Tool](https://github.com/aboood40091/SARC-Tool/releases/latest) and extract the contents of zip file to the same directory where your extracted SZS files are located.
* `cd` to that folder.
* Type in `sarc_tool main -o <file>` and replace <file> with your SZS files's name.
* You'll get a MSBT file. You can now delete the original SZS file.
* Repeat the process for all SZS files.

Proceed to [Translating](https://github.com/bandithedoge/switch-pl/wiki/Translating).