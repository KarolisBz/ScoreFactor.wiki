# 🧰 What you'll need
**Hardware**
* Score Factor Hardware setup
* SD Card 16GB or larger
* Card reader (if your computer doesn’t have an SD card slot)

**Software**
* belenaEtcher
* The .img file
* 7-zip or alternative software to unzip .img file

## 💾 Steps to Flash the SD Card:
1. Download the .img file: [.img file](https://drive.google.com/file/d/1jJxrMzfImM3V8aVEdg-5bp101oluuj1U/view?usp=sharing)
2. Install and open Balena Etcher: [Download](https://etcher.balena.io/)
3. Insert SD card into computer, any old data on the drive will be overwritten
4. In Balena, click flash from file and select the .img file
5. Double check the correct drive is selected and click flash
6. Once the process has complete, you can eject and remove the SD card
7. 🎉 The Software will now run on boot of pi once you insert the SD card 🎉

## 📌 DEV NOTES:
If you're using an SD card larger than 16GB, you'll need to manually expand the partition on the Raspberry Pi to utilize the additional available space. Currently, using an SD card larger than 16GB is not necessary for the project.