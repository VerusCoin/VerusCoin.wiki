For Ubuntu 18.x you need to install a couple of dependencies before starting the wallet or komodod. This requires root access: 
```
sudo apt-get install libgconf-2-4
sudo apt-get install libcurl3
```

With the above dependencies installed Agama will start and load the parameters needed to begin operation. Wait until the download finishes and exit back out of the Agama wallet. Once it completely exits start it up again. It should operate normally now.

VerusCoin details and the VRSC wallet.dat are stored in ~/.komodo/VRSC and you should consider backing the wallet.dat file up carefully and securely.

CPUs older than 5 years may not have AES-NI instructions, so as mentioned in the announcement, please check https://www.cpuid.com/softwares/cpu-z.html before installing to be sure that you can mine Verus. We will release a version of the wallet that works on older PCs in the future, but it will only be for staking.
