**Clustering of sub functions and functions into sub systems in glass box:**

![screenshot 22](https://user-images.githubusercontent.com/46933601/53087720-d1225780-352d-11e9-9166-56bd8b131204.png)




**Identified Sub System list:**

| **Sl. No.** | **Subsystems**          |
|-------------|----------------------------|
| **1.**      |Input system               |   
| **2.**      |Maze unit              |   
| **3.**      |Notification system                    |         

**Functional tree vs component hierarchy**

![screenshot 18](https://user-images.githubusercontent.com/46933601/53087631-9b7d6e80-352d-11e9-85e9-4183e408ab21.png)


**Interaction details:**

**1.Energy interactions**:Energy that must be transmitted or shielded between the sub systems.

**2.Data interactions** :Signals(tactile,acoustic,electrical,visual,etc) that must be processed from one system to the next.

**3.Material interactions**: Solids,liquids and gases that flow from one sub system to next. 

**4.Spatial interactions**: Geometrical dimensions,degrees of freedom,tolerances and constraints that must be maintained between the sub systems.

In this context '1' refers to yes and '0' refers to no.

**Comparison with respect to Sub system 1:**

|                      | Sub System 2 | Sub System 3 | 
|----------------------|--------------|--------------|
| Energy Interaction   |   1          |      1       |    
| Data Interaction     |   1          |      0       |
| Material Interaction |   0          |      0       |   
| Spatial Interaction  |   1          |      1       |  

* Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 2 and 3 from 1. 

**2.Data interaction**:There will be data interaction between the sub systems 1 and 2 because signals are sent through sub system 1 to sub system 2.And similarly between subsystems 1 and 3.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 1.

**4.Spatial interaction**: There will be  spatial interactions between sub systems 1,2 and 1,3 as they are attached to each other  
 

**Comparison with respect to Sub System 2:**

|                      | Sub System 1 | Sub System 3 |
|----------------------|--------------|--------------|
| Energy Interaction   |   1          |    0          |
| Data Interaction     |   0           |        1      |
| Material Interaction |    0          |         0     | 
| Spatial Interaction  |          1    |       0       |  
* Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 1 and 2.

**2.Data interaction**:There will be data interaction between the sub systems 2 and 3 because outputs are sent through sub system 2 to sub system 3.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 2.

**4.Spatial interaction**: There will be spatial interactions between sub system 1 with respect to sub system 2. because maze unit and input unit are assembled together.

**Comparison with respect to sub system 3:**

|                      | Sub System 1 | Sub System 2 |
|----------------------|--------------|--------------|
| Energy Interaction   |       1      |      0       | 
| Data Interaction     |       0      |      1       | 
| Material Interaction |       0      |      0       |   
| Spatial Interaction  |       1      |      0       |  
 * Explanation: 

**1.Energy interaction**: There is direct flow of energy between sub systems 1 and 3

**2.Data interaction**:There will be data interaction between the sub systems 2 and 3 to notify the outputs.

**3.Material interaction**: There will be no material flows in between the sub systems with respect to sub system 3.

**4.Spatial interaction**: There will be spatial interactions between sub system 1 and 3 because notification subsystem is attached to the input system.


