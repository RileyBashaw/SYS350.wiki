I started the lab by downloading the ISO and creating a boot drive for ESXi using Rufus, which allows for configuring a USB drive as a bootable disk for an OS.

I then plugged it into my blade, and accessed it via my credentials given in the class and accessed it remotely.

After this, I utilized iKVM function on the server to start my installation and boot from USB.

I selected the smaller drive to install to so I wasn't installing the ISO to the OS drive of the server.

I utilized the default settings and got my DHCP IP for my server which was 192.168.3.201, and configured my server utilizing my DHCP IP and our DNS, which was both 192.168.4.4 and 192.168.4.5.

(Didn't get any screenshots until Deliverable 1).

Deliverable 1:
![unnamed](https://github.com/user-attachments/assets/d33ed4f1-d572-4b27-ad40-70c5237e15fd)

I then was able to edit the names of my datastores to match the requested format - datastore1-superX (where X is the number I was assigned for my super).

Deliverable 2:
![image](https://github.com/user-attachments/assets/b8ff13ea-be0f-4930-9a77-6a1fd5eae2ce)

![image](https://github.com/user-attachments/assets/47a16219-a9ee-4cbe-8640-b25ab844daa4)

My datastore2 was still there from a previous user, so I wiped it and reformatted, creating a new datastore2 and only chose about 500gb of the disk to utilize since it was on my SSD.

![image](https://github.com/user-attachments/assets/6baae2e2-1f32-47b8-979c-f8574f34f2ec)

While working on installing my PFSense VM, I chose the option for ESXi 6.5 compatibility, as well as FreeBSD 64bit under the Other Guest OS Family.
![image](https://github.com/user-attachments/assets/0efd8153-b3a7-4f65-a230-1141428c0542)

Used Thin Provisioned by selecting it under disk provisioning.
![image](https://github.com/user-attachments/assets/67cb143f-2f7f-4dbb-9215-6671593ee3f5)

![image](https://github.com/user-attachments/assets/db16e4c8-8bd7-4b6c-95e0-b3c86587833c)

Set the ram to 2048mb (2GB), and added an additional network adapter, 1 is set to VM Network, and 2 for 350-Internal.


Setting up PFSense:
![image](https://github.com/user-attachments/assets/fb29cd31-3673-4a8c-9a56-1f761cd786c6)
Set WAN with default aside from IPv4 gateway and IPv4 address.

Address: 192.168.3.11/24
Gateway: 192.168.3.250


Setting up mgmt1:
![image](https://github.com/user-attachments/assets/70a75727-9128-47e1-8246-14072fdfef23)
Followed the guide in regards to the setup.
5GB Ram, 2 CPU cores, 30GB Thin Disk.

Set it up with the VM Network and did the minimal installation utilizing Xubuntu.

![image](https://github.com/user-attachments/assets/b6bd35bd-0d94-4237-9767-3d3d3dca2474)

Erased disk to create installation and set password and username.

Deliverable 3:
![{D282B86A-BC62-4BC4-BD5B-F3D7CEB9E197}](https://github.com/user-attachments/assets/504195d0-fb60-43b0-b9b7-9858f1c5e666)

Deliverable 4:
![{73501D75-3E85-4627-AAA9-157FADC96C44}](https://github.com/user-attachments/assets/fcf73e09-e5d6-4acf-8244-a88056fbbc89)


Reflection:

This lab was quite easy by comparison to what I expected. I was able to complete installation quite easily and really only encountered any issues once I was trying to initially install, because the previous user had left their blade unwiped, so I just had to wipe the machine and install ESXi once again. I was quite confused at the start of the lab given I wasn't sure why the root password wouldn't work, and it was due to the fact that the previous owner had set their own while I didn't realize it was unwiped. After this issue was fixed I was set to get things installed, and it didn't take too long to figure things out. 


