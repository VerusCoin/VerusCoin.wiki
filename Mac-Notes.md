Before running Agama or komodod you need to have xcode and gcc 5 installed. You also need to set the OS to allow non-app store apps to run.

For Mac OSX versions prior to High Sierra, you need to get a v0.3.4-beta or later version of the Agama-Mac*.dmg file to run the Verus enhanced Agama wallet.

You can install xcode from the Apple App Store.

You can install gcc 5 using brew. To install brew (if you haven't already), first start a terminal window. Then, run
```
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```
Once you have brew installed you can install gcc 5:
```
brew install gcc@5
```
I tried to launch Agama on a clean Mac install and it told me the settings did not allow it. 
I went to the Mac System Preferences/Security and Privacy and it showed Agama as blocked. I was able to allow it to run in the Security and Privacy System Preferences.

With the above dependencies installed and Agama enabled in Security and Privacy it will start and load the parameters needed to begin operation. Wait until the download finishes and exit back out of the Agama wallet. Once it completely exits start it up again. It should operate normally now.

VerusCoin details and the VRSC wallet.dat are stored in ~/Library/Application\ Support/Komodo/VRSC and you should consider backing the wallet.dat file up carefully and securely.


CPUs older than 5 years may not have AES-NI instructions, so as mentioned in the announcement, please check https://www.cpuid.com/softwares/cpu-z.html before installing to be sure that you can mine Verus. We will release a version of the wallet that works on older PCs in the future, but it will only be for staking.