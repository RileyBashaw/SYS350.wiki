I will be starting this Lab from Part 2 and on, due to the nature of not having the Class Webserver available to me at this time. 
Deliverables 1-3

## Part 2

To start, I have to create an RBAC folder within the folders view. I must do so for 3 users (Alice, Bob, and Charlie) and a shared-vms folder.

![{87D21C8E-D6C9-4D6B-976E-0679F7EBF5A0}](https://github.com/user-attachments/assets/49763848-ba81-4096-8dee-1b0cb2612f78)

Then, add them to AD groups.
sys350-power-user (alice)
sys350-restricted-user (bob and charlie)


I tried connecting to vCenter as Bob as a test (I got rejected as I should)
![{4F91F675-D1EC-4D66-9D31-EC9D5D0F17E7}](https://github.com/user-attachments/assets/0704e63e-06eb-44e5-9e87-d3ece4c4bffa)

Adjust Alice folder to look like so:
![{9B91B58D-0F09-4F1E-9A11-73812AE7D3A9}](https://github.com/user-attachments/assets/9a624788-c685-441e-8036-d63d84235fd8)

Drop a VM in it and be sure to give it the same permissions you gave the user for the folder but now for the VM.

DELIVERABLE 4
![{352D9BD2-7FF3-4FAA-B1E0-171EE7EFF720}](https://github.com/user-attachments/assets/10f77c5b-e507-4490-a0d1-790bf8bdc6d6)

Move the same Rocky server into the shared-vms folder now.

Give the folder permissions for both groups to access:

sys350-power-user
sys350-restricted-user

Add the permissions for sys350-restricted-user to access the Rocky VM as well, but make sure to give access as a normal VM user rather than a power one.

Deliverable 5:
![{80563D05-B4F6-4327-A828-7048071C0D0B}](https://github.com/user-attachments/assets/9003ce18-4c27-4646-977e-b5af97f6b458)
As you can see, after giving Bob restricted permissions, he is unable to take a screenshot with his account permissions.


My next task is to get a clone of virtual machine console user and modify it so Charlie and Bob are unable to power on and off the VMs.

Go into vSphere Client using rileybashaw-adm account.
Move over to the vSphere Client Administration panel.
![{4F7CD8C3-FFB3-4337-B3CD-157B2DFA5D72}](https://github.com/user-attachments/assets/48e438ca-4380-42c9-88bc-09463a91e0a5)

Clone "virtual machine console user".
Rename it "virtual machine console no power user"

Modify the settings so it is unable to turn off and on the power of the desired VM you apply it to.

![{C39A2A24-511C-43C0-AE20-4CCC7012322B}](https://github.com/user-attachments/assets/0c427bc2-77db-4100-8be4-6d692f525932)
As you can see in the above screenshot, power on and off have been disabled.

Deliverable 6:
![{4A070411-99BF-4A50-BA2C-5E7AC8D366BC}](https://github.com/user-attachments/assets/268b5d6a-8142-4406-8345-f12f42da9035)
Here you can see Charlie is unable to mess with the power settings (turning the vm off and on).


Reflection:
I really didn't come across many issues aside from when I was attempting to apply role settings to the folders/vms. I didn't realize at first that the roles also needed to be applied to the VMs within the folders, which was shortly fixed after I realized the issue. After this issue was resolved, I was able to quickly resolve my permissions issue, as Alice was unable to see the VM prior to adding permissions to the VM as well. I was unable to do the first part of the lab due to the class server being down at the time of this lab. To summarize the part before, an NFS (Network File System) server via vSphere is meant to allow access for files on a remote computer as if they were local. So for the people accessing it, the users access the files on the drive that were put there, not just copies. The setup would have gone through connecting our class server to my machine for access, however given that is unavailable the best I could do is explain it.
