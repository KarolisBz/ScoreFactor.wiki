**This Guide will walk you through setting up and running the prototype for **_Development_**.**
> If you only want to install the working software on an existing setup, you can find out how to here [Flash & Play Guide](Flash-&-Play-Guide).

***
### 🧰 What You’ll Need
***
**Hardware:**
* 1 × Raspberry Pi Zero 2W 
* 5 × Digital Vibration sensors
* 1 × LED Matrix display ( 32 x 64 pixels )
* MicroSD card (with OS installed)
* USB power supply
* Modified USB wire
* RGB Matrix Bonnet
* Small Phillips Screwdriver

**Software:**
* Raspberry Pi OS 64bit <- preferably LITE version to improve performance
* This Github (to clone the repo)

**Dependencies**
* Make sure you have build-essentials installed to compile the libraries below
```
sudo apt update
sudo apt install build-essential
```


Further details can be found at [Hardware Used](Hardware-Used)

***
### 🔌 Test-rig Hardware Setup
***

Hardware diagram can be found at [diagram](Project-Architecture#c-project-file-system)

1. Connect your RGB matrix bonnet to your pi
2. Connect the vibration sensors to the bonnet, make sure the wires connect as image below: Red = power, green = signal, black = ground
<img src="https://github.com/user-attachments/assets/1f1e27dc-36d9-469e-b8c1-ab496a21a338" width="500" />

3. Connect your stripped USB to power
<img src="https://github.com/user-attachments/assets/40d9a11d-a9c8-488f-b975-d3fefba7a83e" width="500" />

4. Connect your 16 pin matrix to your led screen and Pi, insure positive (red) part is in place like image
<img src="https://github.com/user-attachments/assets/1ec1bcb9-adca-41c7-8841-8ad0589837a5" width="500" />

5. connect led power cables to power connector
<img src="https://github.com/user-attachments/assets/678e4a10-7aa2-43c6-bfda-30eda19fcadc" width="500" />

6. insert your SD card
7. Plug in power bank to USB


***
### ⬇️ Installing
***
1. go to pi/home
```
cd ~/pi/home
```

2. Clone the repository
```
git clone https://github.com/KarolisBz/ScoreFactor.git
```

3. Fetch the submodules
```
cd ScoreFactor
git submodule update --init --recursive
```

4. navigate to pi-controller inside Repo
```
cd ScoreFactor/pi-controller
```

5. Clean old binaries
```
make clean
```

6. compile pigpio library
```
cd lib/pigpio
make
```

7. make rpi-rgb-led-matrix
```
cd ../rpi-rgb-led-matrix
make
```

8. make Score Factor binaries
```
cd ../../
make
```

9. You can run the file with the following command
```
sudo ./build/run --led-slowdown-gpio=2
```
* use led-slowdown-gpi=2 to slowdown the gpio pins to reduce noise on the LED matrix

10. You can run program on boot via the guide here: [boot guide](Run-On-Boot)


***
### 🧑🏻‍💻 IDE & Development
***

* The Raspberry Pi Zero 2W has limited memory and may struggle with SSH-based tools that attempt to download and run extensions on the Pi—such as Visual Studio Code's Remote SSH.

**For a smoother experience:**
* Use only essential extensions in your IDE, or
* Use the built-in nano editor directly via the Pi's CLI.
* Alternatively, you can edit the code on your PC and sync it to the Pi when you're ready to compile.
```
-- sync an entire folder:
rsync -avz ./pi-controller username@ip-address:/home/A3/
```

***

**To transfer files from your Raspberry Pi to your Windows PC using WSL, you can use the following scp command:**
```
scp -r A3@raspberrypi-ip:~/pi-controller/build/. /mnt/c/Users/PC-USER/Desktop/
```
* **NOTES**
* /mnt/c/Users — This is how WSL accesses your Windows file system. You can change the destination path to wherever you want the files to be saved.
* PC-USER — Replace this with your actual Windows username.
* pi-user — Replace this with your Pi's username (e.g., pi or A3).
* raspberrypi-ip — Replace with the IP address of your Raspberry Pi.
* ~/pi-controller/build/. — This is the source directory on the Pi that you're copying from. You can change it to any other directory if needed.


***
### 🧑‍🎨 Project Modification
***
For easy modification, I have described the project Architecture at [Project Architecture](Project-Architecture) which contains both the code structure and how it interacts with the hardware.



