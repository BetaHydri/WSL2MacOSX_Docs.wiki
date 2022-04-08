### 1. Install WSL on Windows 11 and reboot
wsl.exe –install

[doc] https://docs.microsoft.com/en-us/windows/wsl/install

### 2. Add nestedVirtualization to the end wsl2 config file (If the file doesn't exist, create it).
- C:/Users/<Your_user>/.wslconfig 

[wsl2]

nestedVirtualization=true

### 3. Download and install Docker for Windows and reboot
https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe 
![image](https://user-images.githubusercontent.com/33145073/162476379-beecb926-247d-425c-9fba-2822f63fe030.png)

![image](https://user-images.githubusercontent.com/33145073/162476403-fe526005-37c8-4889-9dbb-8e4e26854437.png)

![image](https://user-images.githubusercontent.com/33145073/162476426-76358fc7-83ce-45c0-9e14-9bcceccd0703.png)

![image](https://user-images.githubusercontent.com/33145073/162476446-41630417-cd49-49d5-8639-e6a5f34f860e.png)

### 4. Ensure x11-apps is installed. Use the command:
- sudo apt update && sudo apt upgrade
- sudo apt install x11-apps -y
- sudo apt install cpu-checker
- kvm-ok

![image](https://user-images.githubusercontent.com/33145073/162476536-bfa33b22-5f5c-4eea-96bc-f05fb218323e.png)

### 5. Finally Run Docker command inside wsl bash - to run MacOSX big-sur or monterey
1. sudo su
2. big-sur MacOSX:

`docker run -i
 --device /dev/kvm
 -p 5999:5999
 -p 5998:5998
 -v /tmp/.X11-unix:/tmp/.X11-unix
 -e "DISPLAY=${DISPLAY:-:0.0}"
 -e EXTRA="-display none -vnc 0.0.0.0:99,password=on"
 sickcodes/docker-osx:big-sur`


 -----------------------------------------------------------------------------------------------------------------------------------------

1.	sudo su
2.	Monterey MacOSX:

`docker run -it
    --device /dev/kvm
    -p 5999:5999 \
    -p 5998:5998 \
    -v /tmp/.X11-unix:/tmp/.X11-unix
    -e "DISPLAY=${DISPLAY:-:0.0}"
    -e EXTRA="-display none -vnc 0.0.0.0:99,password=on"
    -e GENERATE_UNIQUE=true
    -e MASTER_PLIST_URL='https://raw.githubusercontent.com/sickcodes/osx-serial-generator/master/config-custom.plist'
    sickcodes/docker-osx:Monterey`

Sample docker imaging install process output:

![image](https://user-images.githubusercontent.com/33145073/162476786-1d974d02-87e5-4096-8468-bf6cbdecb48a.png)

### 6. Set VNC password to be able to connect with VNC Viewer. 
-	Type: _**change vnc password**_ into the docker terminal and set a VNC password (must be repeated when restarting MacOSX docker image)
-	Next follow: **STEP 7**
-	(When you want to stop QEMU and stop Docker image type: q)
-       To start docker image: docker start -a -i `docker ps -q -l`

![image](https://user-images.githubusercontent.com/33145073/162476839-83341443-d1f2-4391-8222-f067a301a096.png)

### 7. Download VNC Viewer for Windows and connect to MACOSX
Download VNC Viewer for Windows | VNC® Connect (realvnc.com)
-	Start VNC Viewer and connect to localhost:5999 (Docker MACOSX) 

![image](https://user-images.githubusercontent.com/33145073/162476884-86e6e09e-a499-43a0-beda-ebaa086adbfd.png)

-	Type in VNC password that you have set in step 6
![image](https://user-images.githubusercontent.com/33145073/162476955-0b5f8d72-215c-46c0-9294-2d5a96f1d997.png)

-	Wait until installation screen appears this may happen after several automatic reboots

![image](https://user-images.githubusercontent.com/33145073/162476996-b36653f2-50d7-4a29-a4b1-0a00f34eb1e9.png)

### 8. Installation Screen 1st prepare/erase partition and then install MacOSX
-	Select Disk Utility to erase QEMU Hardisk Media (Virtualized: First Disk)


![image](https://user-images.githubusercontent.com/33145073/162477058-7b466e93-dec9-4122-8c92-a0a44b359f83.png)

![image](https://user-images.githubusercontent.com/33145073/162477084-197eb582-ef56-49a9-9197-6e52b24ce97c.png)

-	After HDD has been erased, **exit ** disk utility and Install MacOSX

![image](https://user-images.githubusercontent.com/33145073/162477151-bd2da2e6-28f2-41aa-a424-cb422c483849.png)

![image](https://user-images.githubusercontent.com/33145073/162477168-6e194702-2768-4431-8ef9-59dd054ca693.png)


-	Install MacOSX Big-Sur on the erased HDD (can take up-to 2-3 hours)

![image](https://user-images.githubusercontent.com/33145073/162477212-5153d379-3f7a-41d7-993e-9fec48680143.png)

![image](https://user-images.githubusercontent.com/33145073/162491514-98984bb6-f631-4c7f-8fc3-984434bed1ff.png)

Finally, MacOS (Monterey) is running

![image](https://user-images.githubusercontent.com/33145073/162501022-7e6f7731-e18a-456f-89c0-e4863894b43e.png)








