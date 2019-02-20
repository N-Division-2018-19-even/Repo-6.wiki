**Clustering of sub functions and functions into sub systems in glass box:**

![screenshot 16 _li](https://user-images.githubusercontent.com/46933601/53082387-c0b8af80-3522-11e9-94e1-6bda730d59aa.jpg)





**Identified Sub System list:**

| **Sl. No.** | **Subsystems**          |
|-------------|----------------------------|
| **1.**      |Coding system               |   
| **2.**      |Sensing system              |   
| **3.**      |Movement                    |         
| **4.**      |Notification system         |      

**Functional tree vs component hierarchy**

![screenshot 12](https://user-images.githubusercontent.com/46933601/53082703-6c61ff80-3523-11e9-8f77-2cbac062eb9e.png)

**Interaction details:**

**1.Energy interactions**:Energy that must be transmitted or shielded between the sub systems.

**2.Data interactions** :Signals(tactile,acoustic,electrical,visual,etc) that must be processed from one system to the next.

**3.Material interactions**: Solids,liquids and gases that flow from one sub system to next. 

**4.Spatial interactions**: Geometrical dimensions,degrees of freedom,tolerances and constraints that must be maintained between the sub systems.

In this context '1' refers to yes and '0' refers to no.

**Comparison with respect to Sub system 1:**

|                      | Sub System 2 | Sub System 3 | Sub System 4 |
|----------------------|--------------|--------------|--------------|
| Energy Interaction   |   0          |      1       |     0        |
| Data Interaction     |   1          |      1       |     0        |
| Material Interaction |   0          |      0       |     0        |
| Spatial Interaction  |   0          |      0       |     0        |

* Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 1 and 3 because movement controlled by coding.

**2.Data interaction**:There will be data interaction between the sub systems 1 and 2 because signals are sent through sub system 1 to sub system 2.And similarly between subsystems 1 and 3.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 1.

**4.Spatial interaction**: There will be no spatial interactions between sub systems with respect to sub system 1. 
 

**Comparison with respect to Sub System 2:**

|                      | Sub System 1 | Sub System 3 | Sub System 4 |
|----------------------|--------------|--------------|--------------|
| Energy Interaction   |   0          |     1         |1              |
| Data Interaction     |   1           |        0      | 1             |
| Material Interaction |    0          |         0     |      0        |
| Spatial Interaction  |          0    |       1       |    0          |
* Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 2 , 3 and 2, 4 because notification, sensing and movement need a power supply.

**2.Data interaction**:There will be data interaction between the sub systems 2 and 1 because signals are sent through sub system 1 to sub system 2.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 2.

**4.Spatial interaction**: There will be spatial interactions between sub system 3 with respect to sub system 2.because sensors will be embedded on the movement subsystem 


**Comparison with respect to sub system 3:**

|                      | Sub System 1 | Sub System 2 | Sub System 4 |
|----------------------|--------------|--------------|--------------|
| Energy Interaction   |       1      |      1       |      0       |
| Data Interaction     |       1      |      0       |      0       |
| Material Interaction |       0      |      0       |      0       |
| Spatial Interaction  |       0      |      1       |      1        |
 * Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 3 , 1 and 3 , 2 because notification, sensing and movement need a power supply.

**2.Data interaction**:There will be data interaction between the sub systems 1 and 3 to control the movement.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 3.

**4.Spatial interaction**: There will be spatial interactions between sub system 3 with respect to sub system 2 and 4. because sensors will be embedded on the movement subsystem and similarly notification system will be also attached to the movement subsystem.

**Comparison with respect to system 4:**

|                      | Sub System 1 | Sub System 2 | Sub System 3 |
|----------------------|--------------|--------------|--------------|
| Energy Interaction   |  0            |     1         |      0        |
| Data Interaction     |      0        |      1        |       0      |
| Material Interaction |      0        |     0         |         0     |
| Spatial Interaction  |       0       |       1       |          0    |
* Explanation:  

**1.Energy interaction**: There is direct flow of energy between sub systems 4,2 because notification and sensing need a power supply.

**2.Data interaction**:There will be a data interaction between the sub systems 4,2. because Notification needs the data acquired by the sensing unit(sensors) to notify the user.   
     
**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 4.

**4.Spatial interaction**: There will be spatial interactions between sub systems 2 and 4. because Notification system is attached to the movement system.