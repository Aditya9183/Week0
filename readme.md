# Video Summary
End goal of a chip design is run some particular task or application
1. testing the app using gcc compiler and compare the output (O0) to the specs ( C model) output (O1). Having O0 = O1 makes sure that we can freeze on the specifications.
2. Writing soft copy of hardware using RTL and again measure its output (O2) and checking if O2=O1 this ensures that the application runs on the hardware which is made using verilog.
3. Making our code synthesisable ( gate conversion).<br>
   * Gate level netlist (synth p1)<br>
   * Macros (synth RTL).<br>
   * Analog Ips  (func RTL)
4. SoC integration and observe output O3 and see if O3=O2=O1.
Micro Controller = micro processor + Macros + Analog Ips.
5. After that GDSII file is created and send to the factory (tapeout) and the we get the chip from them (tapein).
6. After integrating all the other requirements for the chip to actually run a program we observe our application output (O4) and making sure O1=O2=O3=O4 thus making sure our chip design is successfully completed.

# Setting Up the Environment
## Oracle virtual machine link
https://www.virtualbox.org/wiki/Downloads<br>
## System Check <br>
<img width="579" height="281" alt="Screenshot from 2025-09-20 10-47-03" src="https://github.com/user-attachments/assets/587ce869-a0c2-46f8-ae83-31a24511a349" /> <br> 
## Tool Check
### Yosys
```
$ sudo apt-get update 
$ git clone https://github.com/YosysHQ/yosys.git
$ cd yosys
$ sudo apt install make (If make is not installed please install it)
$ sudo apt-get install build-essential clang bison flex \
libreadline-dev gawk tcl-dev libffi-dev git \
graphviz xdot pkg-config python3 libboost-system-dev \
libboost-python-dev libboost-filesystem-dev zlib1g-dev
$ make config-gcc
$ make
$ sudo make install

```
<img width="854" height="205" alt="Screenshot from 2025-09-20 10-00-46" src="https://github.com/user-attachments/assets/c92a1ba8-ddac-45ea-8539-be5621c23a3d" /><br>
<img width="934" height="208" alt="Screenshot from 2025-09-20 10-05-04" src="https://github.com/user-attachments/assets/36df7ddd-d559-425e-bb02-d3ff9ef8eb20" /><br>
### Iverilog
```
sudo apt-get update
sudo apt-get install iverilog
```
<img width="934" height="671" alt="Screenshot from 2025-09-20 10-06-01" src="https://github.com/user-attachments/assets/20d7f841-eabd-4e91-a41c-42291632f2f3" /><br>
### gtkwave
```
sudo apt-get update
sudo apt install gtkwave
```
<img width="1109" height="941" alt="Screenshot from 2025-09-20 10-07-22" src="https://github.com/user-attachments/assets/abb2278c-7db2-438d-ad5a-d994406376f5" /><br>
