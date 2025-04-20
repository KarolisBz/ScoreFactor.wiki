This Guide will walk you through setting up and running the prototype for **_Development_**

### 🧰 What You’ll Need
**Hardware:**
* 1 × Raspberry Pi Zero 2W 
* 5 × Digital Vibration sensors
* 1 × LED Matrix display ( 32 x 64 pixels )
* MicroSD card (with OS installed)
* USB power supply
* Modified USB wire
* RGB Matrix Bonnet

**Software:**
* Raspberry Pi OS 64bit <- preferably LITE version to improve performance
* This Github (to clone the repo)

Further details can be found at [Hardware Used](https://github.com/KarolisBz/ScoreFactor/wiki/Hardware-Used)

### Installing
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
