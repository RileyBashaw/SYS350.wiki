### Part 1:

Step 1:

Start by creating pointer records with the following addresses on ad350

nested1: 10.0.17.20
nested2: 10.0.17.30
nested3: 10.0.17.40

![{6CFE03DA-A87C-41BF-9901-846A70C3B0F8}](https://github.com/user-attachments/assets/fbd05a37-5ab9-4226-96ca-1caed5557d17)

![{B48404A2-9D8A-4A0F-A078-2DA679919962}](https://github.com/user-attachments/assets/0c1daa70-14ca-417e-963c-e976fd3c6251)

As you can see, they can be seen added to both the Forward Lookup and Reverse Lookup Zones.

# Deliverable 1: Here you can see the following A records for nests 1-3.
![{0AC4DAD0-9CA6-4A53-B184-EF658C1AE021}](https://github.com/user-attachments/assets/5a4eca20-1eed-4811-a0e2-46952f3a5b99)


Step 2: ESXI Auto-Start

Enable autostart by going to Host>Manage>System>Autostart
![{EA09A32C-5350-4F69-BAFE-D0B0B186FB7D}](https://github.com/user-attachments/assets/42425e70-1e9f-451c-82a2-0bfc425075ef)

Change the order to the same as shown:
![{AC5B9941-7E72-4DAC-8197-F3270551BBEA}](https://github.com/user-attachments/assets/8cc5a6f6-5541-486c-b714-93abdd8900f0)

Step 3: ESXi Virtual Appliances

Now it's time to get the ESXi appliance installed using the OVA template File - Get it via the class server web page.

(However I got it locally from a friend (Ainsley) Due to the server not functioning correctly.

I uploaded the file locally and was able to get it to utilize the template.

Rename the VM to nested1.

The template given is fine and accepts my OVF template.

![{FFD8E512-79B0-4F5B-8F86-70D6DA507AAA}](https://github.com/user-attachments/assets/e16110c6-2e28-4484-8047-dee03cd1fc7f)

Agree to all the conditions/license agreements!

Select the "Thin Provision" and Datastore 1.

![{2BEB15DD-63C8-4347-A7D4-1B2C731A26D4}](https://github.com/user-attachments/assets/834cab28-0ddc-432f-989c-6a37709387b0)

Select 350 Internal Network.
![{86484D32-B63E-44AC-83C7-6CCCFF517560}](https://github.com/user-attachments/assets/18cdc3a0-60d7-4727-b160-bfafcced45c4)

Follow the customization template as shown:
![{2FDE7CD2-8BB9-4F27-9D93-F4360B782BF1}](https://github.com/user-attachments/assets/d69ed7b4-fe27-4a2c-b517-5d5e12c07b24)
![{0B59DD51-D44A-4284-AD6D-E22E03FA0104}](https://github.com/user-attachments/assets/529b26c9-f8ee-4051-916f-845a1e3bed0b)

![{3E36FAC7-10C0-4AC3-B198-4DF171ECB52F}](https://github.com/user-attachments/assets/3df520be-fa22-4abc-b897-45c5dc9b6e47)
![{D9340C63-4D41-4926-901D-D786F94C29A4}](https://github.com/user-attachments/assets/89e9a3b4-7145-4c07-80d2-9cf5e2b93474)

At this point, you will be ready to complete!
![{266B3582-8932-494F-BC11-FAF58177112F}](https://github.com/user-attachments/assets/1a880474-a551-49e4-a62b-52370a254d87)

Click finish!

Repeat these same steps for nested 2&3!

![{B26DD1A2-D3AD-477C-A3AA-A6772DDCD8BB}](https://github.com/user-attachments/assets/f7d3e131-40a1-4497-add0-e75bbc75389d)

Default password for all was set differently from my standard chosen password so it took me a while to figure out.

Add these nested VM's ips to create new hosts in host view!

# Deliverable 2:
Screenshot of my hosts
![image](https://github.com/user-attachments/assets/e9ad4b3f-bb7d-4274-9f1f-f814f7e22654)

### Part 2: TEMPLATES

Step 1: Configure DHCP

![image](https://github.com/user-attachments/assets/e915ee19-9d83-400d-9a0d-a5175bc24e20)
Installed
![image](https://github.com/user-attachments/assets/aa086322-124b-4c30-b45c-4332afd8bc54)

Add a new scope:
![image](https://github.com/user-attachments/assets/479d4b18-83b7-4e68-bdb9-605672eedbb2)

![image](https://github.com/user-attachments/assets/26885ae0-58d9-402c-8c05-15cae529bdc9)

Edit the start and end IP and subnet mask:
![image](https://github.com/user-attachments/assets/2ba7a086-b3f0-45c2-8801-c06e75eaa78f)

![image](https://github.com/user-attachments/assets/e46ed018-f121-4300-9252-c9bec9a746fd)

![image](https://github.com/user-attachments/assets/c5bafd10-e063-44ee-bd24-77b4d94c8c74)

Step 2: Create new Ubuntu VM

Allow 443 traffic via firewall on ESXi

Hosts>Super1>Firewall>Configure
(Make sure to do this via vSphere Client)
Outgoing and check all
![image](https://github.com/user-attachments/assets/7cfafc4c-bb19-4e35-8cea-a4a4e9e35a91)

Turn on SSH on ESXi host

![image](https://github.com/user-attachments/assets/4e15d993-5813-4a2d-9339-64024139b226)

Now SSH into super1 via mgmt1

![image](https://github.com/user-attachments/assets/b06c26ce-bc9f-43aa-b076-6b8bfcfb1cc0)

## (I actually decided to go an alternative route given I was having trouble using wget for my image, so I decided to use the standard Xubuntu).


After setting up the base VM on vSphere (select xubuntu in datastore for CDROM, thin provision, 3gb or more of ram, and 350 Internal for network.) My instance on vSphere crashed so I moved over to ESXi Host Client and was able to continue from there.

![image](https://github.com/user-attachments/assets/b7534132-a189-4afa-905b-d6be5f61587d)

THe VM should get a DHCP IP automatically as well given that is set up.

Install VM tools as well.

Set up your OS:

I used the following - 
name: Riley
Computers name: Template
username: template
Standard password, and login automatically

Add the DNS to the wired connection, make sure DHCP is automatic too:
![image](https://github.com/user-attachments/assets/e87940f0-a1d5-439a-9585-65002eb759d6)


install VMware Tools by the prompt:
![image](https://github.com/user-attachments/assets/b8adae01-aa31-47f6-94d8-786d4fb84048)

Follow the install prompt
![image](https://github.com/user-attachments/assets/70232f53-315a-4423-89a8-9ddcff1fdecf)

Here you can see it's fully installed.
![image](https://github.com/user-attachments/assets/2f642c4a-e81f-429b-8a92-67bc16df7be9)

Make sure to power off the VM and remove the CD and point it to the host device.

Make sure Perl is installed too!
![image](https://github.com/user-attachments/assets/0cd6400b-0e11-4bd5-a98d-a38084a7c1ca)

HAD TO CHANGE SCOPE TO 101-250 IN ORDER TO FIX CONNECTIVITY ISSUE!!!

## Step 3:

Now convert the VM to a template (Make sure it's turned off)
![image](https://github.com/user-attachments/assets/fff106ef-17d1-480b-95bd-fd458b984e8f)

![image](https://github.com/user-attachments/assets/7c958e32-2e03-4e50-a6e5-d919d26194a6)

Go to VM Customization Specifications - 
Menu> Policies and Profiles> VM Customization Specifications

Fill in your information:
![image](https://github.com/user-attachments/assets/5cc3930d-fe36-4ebb-b8c3-00e02df6356f)

![image](https://github.com/user-attachments/assets/d430a42c-bfb8-450c-95fd-2bedc627caf1)

## Step 4:
Create new VM from template.

![image](https://github.com/user-attachments/assets/5d1cb899-5ac8-409f-a194-c1bf9efdd210)

I named it Ubuntu-01-riley.

I also chose "Customize the operating system"

![image](https://github.com/user-attachments/assets/9cb8ad70-bfdb-4ff3-b755-7c398bad95a2)

Customize guest OS:
![image](https://github.com/user-attachments/assets/bc0c9769-f1ae-4189-b71f-17562b0a3934)

Finish:
![image](https://github.com/user-attachments/assets/b578068e-5d10-419f-8d47-57747c36f7df)

Here you can see the finished task of the clone:
# DELIVERABLE 3
![image](https://github.com/user-attachments/assets/1b41dc20-7570-41ac-b822-a12b5e295484)

## Step 5:

Download Rocky8 VM ISO and repeat steps to create this as an additional VM.

Uploading it via my personal machine to the datastore2:

![image](https://github.com/user-attachments/assets/95dc9f95-d9bb-41e7-a9da-0b6ab868b16c)
VM creation finalized.

Had to use open vmware tools for Rocky 8:
https://docs.vmware.com/en/VMware-Tools/12.4.0/com.vmware.vsphere.vmwaretools.doc/GUID-C48E1F14-240D-4DD1-8D4C-25B6EBE4BB0F.html

Installed Perl once again!

![image](https://github.com/user-attachments/assets/1f384bae-b514-4830-b490-7106c5478461)

All set and installed with openvm tools running!
![image](https://github.com/user-attachments/assets/d9fcfb0d-0281-4976-9464-40c6ef33ef7c)


One of my major issues with this lab was figuring out why I was unable to connect to my network on the TemplateXubuntu machine. It turns out that the IP was being shared by my Mgmt VM which in turn was within the scope I set. I changed the scope to 101-250 on my DHCP given Mgmt VM was using 10.0.17.100. This was an easy fix once I figured it out, since the Mgmt VM was static and I just had to change the scope for my DHCP. Aside from this everything went quite smoothly, just standard 