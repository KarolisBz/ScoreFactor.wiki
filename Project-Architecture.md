## Software Architecture Outline
![Score Factor Architecture](https://github.com/user-attachments/assets/6df6359f-29ca-4dc8-9377-da9da8b44986)

### C Project File System
```
pi-Controller *<- where all C code is stored, cloned to the PI*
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
