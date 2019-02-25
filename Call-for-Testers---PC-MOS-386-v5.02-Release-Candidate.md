I have created a release candidate for PC-MOS/386 v5.02.  The image is located on my v502 branch here:

[MOS 5.02 Release Candidate 1](https://github.com/the-grue/pcmos386v501/blob/v502/IMAGES/v502/MOS502rc1.img)

I also have a bootable CD version available, but it is kind of buggy at the moment.  I am working on the bugs:

[MOS 5.02 Release Candidate 1 Bootable CDROM](https://github.com/the-grue/pcmos386v501/blob/v502/IMAGES/v502/mos502rc1.iso)

And a first crack at a Live CD version:

[MOS 5.02 Release Candidate 1 Live CD](https://github.com/the-grue/pcmos386v501/blob/v502/IMAGES/v502/mosv502livecd.iso.bz2)

I have made them as close to the original distribution as far as included files, look and feel, and distribution on media.

**New features include:**

**Auto-register script:**  If you build from source, you get a randomly generated serial number for a 25 user $$MOS.SYS.  It also creates a regme.bat file you can run to register your new MOS.  You can use this batch file to register your copy you install from the image above.

**Same look and feel:**  Few cosmetic changes were added beyond updating the v5.01 to v5.02 in the kernel and some apps like install.exe and hdsetup.exe.

**Fixes:**  merged in from the latest code tree which includes some of the old UPDAT501.SYS code, which makes this driver no longer required.

**Single floppy install:**  Everything is included on a single 1.44MB floppy image.

**Updated readme file.**

**NEW 2/24 - Bootable CD-ROM .iso:**  Has some issues, because some components of the install process assume the media is writable.  I am working on resolving this.

**NEW 2/24 - CDLINK builds and works:**  I have updated the floppy image to include a working CDLINK driver.  It has the same contents as the CDROM.

**NEW 2/25 - Live CD:**  Bootable Live CD that includes the majority of the repo.

I am still working some bugs out of my build process, but I was able to get this entire RC to build from PC-MOS itself, which is encouraging.

I will keep any release candidates in my branch for now as I am still working on them and don't want to inflate Roeland's repo with test images.

Feel free to reach out to me if you have any questions, find any issues, etc.  

**Feedback is welcome and appreciated!**