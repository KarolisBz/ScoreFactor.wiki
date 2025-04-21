## Software Architecture Outline
![Score Factor Architecture (1)](https://github.com/user-attachments/assets/b97392e6-27d4-4d35-bea7-d82e9d89147e)


### C Project File System
```
pi-Controller <- where all C code is stored, cloned to the PI*
|
|
--->
   |--> build <- where compiled code is stored*
   |
   |--> include <- where header files are stored*
   |
   |--> lib <- where external libraries (submodules) are stored*
   |
   |--> src <- where source code is stored*
   |
   |--> Makefile <- makefile to compile and link your program*
```

***


## Hardware Architecture Outline
![Hardware Architecture](https://github.com/user-attachments/assets/f820aab8-aca0-4c6c-b8c3-c0546ae45d7a)
