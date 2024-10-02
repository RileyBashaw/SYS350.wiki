Started off the lab by uploading my ISO file for Windows Server 2019 to my ISO Folder on my Datastore Browser.
I pulled the ISO from X:\ISOs\F24\SYS-350 on our local network, and started to upload the file.
![{25E402BB-92E7-4AB5-828D-B101D8CE42AB}](https://github.com/user-attachments/assets/cfa68b53-b297-45de-845b-963f9c0a3b23)

After this, I started to allocate resources for the VM I wanted to create for my Windows Server Installation.

I set my HDD as thin provisioned at 80gb capacity, and 8gb of RAM, and 2 virtual CPUs.

I set it to pull from my Datastore ISO folder for the ISO, and made sure that it was saving VM information to my 1st Drive option. (I have 2 drives).

Make sure to install Windows Server 2019 Standard Evaluation W/ the Desktop Experience so you can have a GUI!
![{31BFC2E8-4D5F-4766-BF40-C6C5F22DEEC2}](https://github.com/user-attachments/assets/b047232f-5981-4187-82c9-4e88216dd8e3)



I then navigated to the search icon and typed in sconfig, which brought me to the configuration prompt. I then started to install all updates from there.
![{691D3C79-2D22-4314-87FE-5F02B43BB9FE}](https://github.com/user-attachments/assets/acec3f1d-63fb-4705-a095-387ad51db242)

![{ABD23464-6CA6-4C05-A0CF-A4D265138CA0}](https://github.com/user-attachments/assets/39b796ab-dbc5-4965-bb9d-86c2c98eb28e)


I was able to set my updates to Manual after performing all possible updates. To enable this, use option 6 and choose M for manual.
![{802948AD-7994-4A34-894E-13062BD09B69}](https://github.com/user-attachments/assets/249a7221-6c04-4676-bb6e-3c3f9997d1e0)

Completing this, I worked on installing SSH and Sysprep the System.

I used the following commands in order to do so, after installing SSH I was able to successfully SSH to my Windows Server via my mgmt1 system.
https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1
![{02C4EE33-835C-4F91-B340-6DFA20ACC345}](https://github.com/user-attachments/assets/31b433e3-18a8-4d69-8cd8-141a34e9ac0e)



SET A BASE SNAPSHOT OF YOUR VM (Important in case you want to have a base config to go back to that doesn't have an admin password set).
