Started off by creating my additional vswitches, MGMT and DMZ.

![{76644EA3-D937-4544-A0CD-1C32A0E87683}](https://github.com/user-attachments/assets/d4908e4a-ba84-46bb-9d0d-bed24a64be4c)

Connected them to PFSense

![{6F4CC332-86B4-4D09-B77A-41CA04BCBF13}](https://github.com/user-attachments/assets/1d14b9b7-6a7a-4d6b-9a47-ddf0fbc5c924)

Configure DMZ and MGMT with IPs for the lan:
![{9CF055DC-23E7-485D-AAA8-4FC7E9CEA830}](https://github.com/user-attachments/assets/83019cd0-89bf-416a-bb37-765122a32670)

Create users for the groups sysadmin and webdev all within your AD Users and Computers: 

![{6D8074A5-8891-4E8F-B4E0-7067A2AF0709}](https://github.com/user-attachments/assets/e8120f6a-4d87-4f70-8657-f52f06a83a35)

![{EE34BF72-527F-4002-8858-0F7834021628}](https://github.com/user-attachments/assets/b9f03422-f42d-482a-b6ee-05ccf786aea0)

![{A9EDEE6C-BC0A-44CF-B301-31A20CC73039}](https://github.com/user-attachments/assets/eb176e25-fafa-43d2-a4c8-54561f37272e)

![{BF7A7315-5A68-42E3-B9AD-38F6AC9E44CE}](https://github.com/user-attachments/assets/7d03bda8-e13f-4288-b27a-05afa11f2bbf)

Folders for cloned vms.
![{71733C89-D4E3-4CC4-9443-51C88A7879C9}](https://github.com/user-attachments/assets/91d26963-d430-44a3-a2b1-3f90091963c4)


Attempted to get the firewall fully working (Should work fully in theory)
![{E05787AA-21CE-441F-A991-D13493D2625F}](https://github.com/user-attachments/assets/2be0923f-210e-4e85-8888-aa1cff5661d5)

![{B5DD3011-5392-4972-A2CF-A465298CE162}](https://github.com/user-attachments/assets/e758b8ee-7fa1-4e4a-aa62-35d715e85fc4)

![{B38AB2BE-FFC0-482F-BB37-6A9BDFF897EE}](https://github.com/user-attachments/assets/6ba7ed5e-d1f5-4605-a023-9092dfa24dd0)


Videos:
https://champlain.instructuremedia.com/embed/da87b931-a86f-4bc9-84e0-ceffa46dfdfa

https://champlain.instructuremedia.com/embed/444001b8-6890-4602-86da-366d016c5137

Reflection: Tried various times to get the network properly accessible, was able to ping both 10.0.6.2 AND 10.0.5.2 *(DMZ and MGMT) from my other machines but were inaccessible from the cloned VMS. permissions were set properly as you can see and AD accounts and groups. Networks were set up properly per my documentation but something kept going wrong. folders were created and properly set. Firewall was also set up as seen in the above pics. The only reason we couldn't get servers fully going was due to the ongoing networking issue. Fortunately however, most deliverables have been completed and time is limited.



## DONE IN COLLABORATION WITH AINSLEY SMITH