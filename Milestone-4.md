Install the following:
sudo apt update

sudo apt install python3-pip

pip3 install wheel

pip3 install pyvmomi

pip3 install pyvim

sudo snap install code --classic


Use "code ." to open visualstudio code.

![image](https://github.com/user-attachments/assets/e8b7866c-76e9-41b6-8fa5-22107edcb0db)

"Sudo apt install git" to get github repo capabilities
I then followed the guide at the link shown to complete my github integration:
https://medium.com/@ak4634/a-step-by-step-guide-to-setting-up-your-github-account-on-ubuntu-69143502b7d0


## DELIVERABLE 1
https://github.com/user-attachments/assets/105ec3c9-570c-4f91-a6ed-4c90264a7223

Deliverable 2 Description:
Since it is not fully function I will give a description of what it does. (Plus I'm limited on time)

The import commands import the given functions into the script.

On line 13 I was attempted to load info from the vcenter-conf.json file (which existed) but for some reason it kept having difficulties.

The following commands on lines 16-18 log me into Vcenter as admin and print that on the screen that I'm logging in.

It then prompts for password on line 20 and the following will try to connect me to it as well as print if it is successful.

I can then select various options to get info about vcenter, so I can get session details, VM details, vCenter info and exit if I please.

If any passwords are incorrectly entered it will say there's an error, or give invalid option if I select a number that doesn't exist from my list.




Reflection:
Was able to successfully get the first parts of the deliverable set up for VS Code and github connection. As you can see, I have my file within my code folder labeled README.md that was my test commit. This was the first deliverable completed for the assignment. You can see this in the attached video deliverable.

Had difficulty getting the code for the first running properly. Was given permission to use base code from Jacob Williams and modified it to make it my own. Used help from ChatGPT to try to get as much variation as I could to make it my own. Ran into issues with vCenter properly working so I was unable to get it fully functional, but from what I know about the code, it would work if I could get around the json file issue on line 13. 

