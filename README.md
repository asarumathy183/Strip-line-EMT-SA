# Strip-line-EMT-SA
**Stripline**

**1. Introduction**

A stripline is a widely used transmission line technique in high-frequency and microwave engineering. It consists of a flat conductive strip placed between two parallel ground planes, and the configuration ensures that the electromagnetic fields are completely confined within the dielectric medium. Due to its low radiation loss and excellent signal integrity, stripline is commonly used in multilayer high-speed printed circuit boards (PCBs), radar systems, satellite communication modules, and other RF applications.


**2. What is a Stripline?**

A stripline (or "strip transmission line") is a type of transmission line that supports the propagation of high-frequency signals in the Transverse Electromagnetic (TEM) mode. It was first introduced in 1954 and has since become a key element in RF and microwave circuit design.

A stripline consists of:

*A center conducting strip

*Dielectric material (substrate) surrounding the strip

*Two ground planes placed above and below the strip

*Its fully enclosed geometry ensures excellent isolation from external electromagnetic interference, making it ideal for sensitive communication systems.

**Construction of Stripline**

A stripline is constructed using the following components:

1. Center Conductor – A thin metallic strip carrying the signal.


2. Dielectric Material – Usually FR-4, PTFE, or ceramic-based substrates.


3. Top Ground Plane – Reference plane at the top.


4. Bottom Ground Plane – Reference plane at the bottom.


**Cross-Sectional Structure**

High-speed transmission line
<img width="301" height="189" alt="image" src="https://github.com/user-attachments/assets/a72a0e2e-da8c-4966-88f0-63bb2267fcb5" />

The symmetrical structure ensures predictable impedance and enhanced signal performance.

**Working Principle of Stripline**

Striplines operate in pure TEM mode, meaning both electric and magnetic field components are entirely transverse (perpendicular) to the direction of propagation.

When a high-frequency signal passes through the conductive strip:

Electric fields form between the conductor and ground planes.

Magnetic fields circulate around the conductor.

The energy remains confined within the dielectric, preventing radiation loss.


Because of this field confinement, stripline offers excellent high-frequency performance and predictable impedance.

**Properties of Stripline**

1.The signal stays inside the board
The metal strip is placed between two ground layers, so the signal is fully inside the PCB.

2.No signal leakage
The signal does not leak outside because it is fully covered. This reduces radiation.

3.Good protection from noise
Outside noise cannot interfere easily. Stripline is well shielded.

4.Same material around the signal
The electric field travels only through one material (dielectric), so the signal stays stable.

5.Low interference with nearby lines
Since the fields are inside, nearby traces do not disturb each other much.

6.Very stable impedance
Stripline gives very accurate and fixed impedance (like 50 ohms), good for high-frequency signals.

7.Works well for high-frequency signals
It is suitable for microwave, RF, and high-speed digital circuits.

8.Less signal radiation
Almost no energy escapes to air—good for sensitive circuits.

9.More loss in dielectric
Because the signal is inside the material, some energy is lost as heat.

10.Good for multilayer boards
Stripline is used in multilayer PCBs where many controlled-impedance lines must be routed

**Types of strip line**

<img width="740" height="660" alt="image" src="https://github.com/user-attachments/assets/0334106a-bce3-451d-a6d7-d9761fb9f6ef" />

<img width="740" height="670" alt="image" src="https://github.com/user-attachments/assets/7abc1139-0638-47cc-8253-00911c71069a" />

**Advantages of Stripline** 

1. **Less noise**
   The signal is protected between two ground layers, so noise cannot disturb it easily.

2. **No signal leakage**
   The signal stays inside the board and does not escape outside.

3. **Good signal quality**
   The signal remains clean and stable.

4. **Accurate impedance**
   It is easy to get 50 ohms or 75 ohms exactly.

5. **Low crosstalk**
   Nearby wires or traces do not affect the signal much.

6. **Works well at high frequency**
   Good for microwave, RF, and high-speed circuits.

 **Disadvantages of Stripline**
 
1. **Expensive**
   Needs multilayer PCB, which costs more.

2. **Hard to check or repair**
   The trace is inside the board, so you cannot touch or measure it easily.

3. **More signal loss**
   The material around the strip absorbs some signal energy.

4. **Difficult to design**
   Needs careful calculations for correct width and height.

5. **Requires more PCB layers**
   Needs two ground planes, increasing PCB thickness.

 **Application**
 
 **Stripline in Radar Systems**

Radar systems send and receive very high-frequency signals (in GHz range) to detect objects like aircraft, ships, and weather patterns.
Inside a radar device, these high-frequency signals must travel from one circuit block to another without losing energy or picking up noise.

This is where **stripline** is used.

* The stripline carries the radar signal **inside the PCB**, fully protected between two ground layers.
* This prevents radiation loss, which is very important because radar signals are extremely sensitive.
* The enclosed design keeps the signal **clean, strong, and accurate**, ensuring the radar can correctly detect distance, speed, and location of objects.
* It also reduces interference from nearby electronic parts.

**Conclusion of Stripline**

Stripline is a highly reliable transmission line used in high-frequency and high-speed circuits. Because the signal is placed between two ground layers, it stays well protected, stable, and free from noise. This makes stripline ideal for applications like radar, satellite communication, 5G systems, and microwave circuits. Although it is more expensive and harder to design than microstrip, it provides excellent signal quality, accurate impedance, low radiation, and low interference. Overall, stripline is an important technology for modern RF and high-speed electronic systems where performance and signal integrity are critical.
