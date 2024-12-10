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

After completing the commands, the system restarted. Complete the last two and set the network config.

SET A BASE SNAPSHOT OF YOUR VM (Important in case you want to have a base config to go back to that doesn't have an admin password set).

After this was all set, I started to set up the rest of my system.
I set the hostname as dc1-riley
I set my domain name as riley.local after installing ADDS and DNS on my panel with management tools
After creating my forest and promoting to Domain Controller, I was ready to add my user.
I added user rileybashaw-adm and added it to Domain Admins and Enterprise Admins.

I then started to add A Records and PTR Records via DBS Manager. Here you can see I have both the 17.0.10 and 3.168.192 reverse lookup zones.
![{2751B859-2DEB-4FDD-91E5-C15CE73AE029}](https://github.com/user-attachments/assets/931a18f0-0003-459c-9ac6-53e72d124e18)

Here you can see I also have the A records for all of my hosts.

![{3B553723-76C7-4080-AFE8-0786A607708E}](https://github.com/user-attachments/assets/28295198-3ad7-4673-aac0-19d417611d63)

In addition I made sure to add records for both my Super and the vCenter as you can see in the screenshots.


Once this was complete, I was able to SSH into the dc1-riley utilizing my mgmt01-riley machine to provide the following information in the screenshot.
 
DELIVERABLE 1
![{CAB361B4-23F4-47D2-BE16-E3C439AD415F}](https://github.com/user-attachments/assets/97279f9a-35d4-4f86-b5e0-2a9dc95dca66)


After this is complete, make sure your mgmt1 vm is on 10.0.17.4 and on the local domain (riley.local).

Then, make sure the vcenter ISO file to your datastore (in my case, datastore 2) attach this ISO to mgmt1's.\


Following this, make sure NSlookup works!  


![{14B0B0D4-4EB0-4634-B0EF-C5FBEC1D7B85}](https://github.com/user-attachments/assets/898710ac-df88-426e-a3cf-0a812c53ce9c)

Go into your VM "manage" section and change NTP server under Time & Date.
Should look like this after being altered:
![{DDB7525F-5CC7-4CE1-83D4-6AF4E8F76B3A}](https://github.com/user-attachments/assets/a050c2e8-a3cb-4920-b573-d6edaec5c0d6)

Set it to run under Services.

Make sure your VMWare iso is mounted within mgmt1, you will know once you can access this:
![{35EFC52C-8A1A-41B9-B7C4-92D47C13D030}](https://github.com/user-attachments/assets/6a4a85a9-21af-44e8-831a-67ffb0fedb1e)

Find the installer for linux 64 bit, and click on the installer.
![{2F420653-D9AE-4A24-879C-EDD24354700C}](https://github.com/user-attachments/assets/f7ab25b8-275e-479b-affc-723231439af1)

![{46CEA84C-3F35-45B1-998B-9CFBCDC2596A}](https://github.com/user-attachments/assets/a5585fd8-ee60-483b-90d0-21f016aa1ac2)

![{9706CEF2-DB51-4AE7-9D49-9CEC83B45B0A}](https://github.com/user-attachments/assets/f70f7cc3-1181-4cc7-9421-223d1d6bb50d)
![{53D1FB1B-3828-4E8E-BE72-E19F8D1B4F22}](https://github.com/user-attachments/assets/be46d81e-7448-4b9a-bb95-f5ed50ffb102)
![{5A8D6CEC-59FA-47D4-A616-DC42D873637C}](https://github.com/user-attachments/assets/832c01ff-734b-4937-a16b-e38af9479e20)

![{655B169F-AE21-4596-A61B-C56B12146C1E}](https://github.com/user-attachments/assets/838b96a7-c3ce-4664-a51b-181e12c3af7b)


![{EA477DE7-A1AE-4D90-A09F-1F7BAAE625DD}](https://github.com/user-attachments/assets/f1b741bc-d3b4-49ce-af68-603482b756ab)
![{24CBD137-F9E2-45EC-8116-4309845AFF14}](https://github.com/user-attachments/assets/f63a963f-8ab8-48fb-ac96-ee0db54384a9)

After the setup is complete for the previous screen, you will be brought to the second part of the setup:

utilize vcenter.local as your domain, and administrator as the given user. Set your password in order to continue and finish the setup.

![{C08BC5B2-D468-409F-BAE5-0E34D969DE39}](https://github.com/user-attachments/assets/7652437d-1b0c-4f54-82d4-a67757667131)

![{CDB29DB1-3B18-4AA5-9EF1-BA2F62591C47}](https://github.com/user-attachments/assets/27eff6b3-2f84-425b-ae5a-c14ae4043617)

Login to your vCenter using admin credentials!
![{3CF799AC-6D39-4E1E-8F26-2646C64022B0}](https://github.com/user-attachments/assets/42648d43-eff4-469e-b443-db35f1e2fbf1)


Stage and Install updates once logged in!
![{939521B6-74CA-465B-AC73-AB787C15CDA2}](https://github.com/user-attachments/assets/c4d15a9c-d2a0-41f7-8bc5-130c0826dded)

After updates are complete (Will take a while and prevent login) It will show Installation has succeeded!
![{E0FC87B9-9642-44B6-9D64-6ECE079735AA}](https://github.com/user-attachments/assets/7147a9a3-3933-4485-9644-c5d4c49f020d)

Deliverable 2:
![{01786C64-6FC6-48E9-AB51-86D3946D6A1D}](https://github.com/user-attachments/assets/a59d277c-e1fb-4d32-9f84-b9d426df5230)

![{1BC8C7C2-4C21-45A5-B6CC-E59748460BF0}](https://github.com/user-attachments/assets/cff4e806-b259-49de-a1f9-28ea8fc8af16)

License applied! 

After applying the license, add SYS350 as a host to the vSphere Client.

![{0B3DEFC3-6085-44C0-899E-17AB5F63788B}](https://github.com/user-attachments/assets/efd75171-cdec-4458-a0f9-1ee719a72ef0)

In order to join my domain, I ran into the issue where my username did NOT include a . in between rileybashaw in my username. Here you can see once the information for your Active Directory is entered, you will have success in joining.
![{73151250-A376-426F-8BC6-F1A8D9450CCE}](https://github.com/user-attachments/assets/5953e27d-3597-413b-8f49-b22e11819fb6)

Add the identity source:
![{2BE1988F-1D81-4285-9D34-6F1E6BBB668C}](https://github.com/user-attachments/assets/14a5c0b4-ceaf-4898-b9f2-10e2aa690d65)

Next, go to users and groups and add Domain Admin after modifying the Administrator group.

![{154D4D6B-A4D8-4CF1-BA76-86D4EA8E6AA1}](https://github.com/user-attachments/assets/4e3056c6-a784-44f7-83af-3749fa8e1f34)

Now, logout of the session once it's saved, and login as a domain user (I used rileybashaw-adm).

Once successful you will see yourself logged in as a domain user!
![{FDF26469-E733-40BA-A5E2-67B73BD8966D}](https://github.com/user-attachments/assets/e3c46872-e7da-4291-8bc4-807cd6299c05)
Deliverable 3


Reflection: This lab was overall not too difficult just took a good amount of time, aside from the issues I encountered regarding the vCenter installation. The license had expired for my ESXi, therefor I was unable to power on and off VMs and create new ones, which is why my installation kept stalling (stuck at 0% initialization for hours). Overall, I feel like I learned a lot from this lab, and it is especially a reminder to make sure I complete milestones on time so I don't run into these issues.


