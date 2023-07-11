Fabrication and testing of strain sensors for long term in-vivo use is ongoing. This page represents the current project status as of 17 June 2023. For CAD files and detailed protocols, please see the CARSS Center GitHub page here] (https://github.com/CARSSCenter/Device/tree/main/Physical%20Sensors/Strain%20Sensor).

## 1. Commercial capacitive strain sensor (EC100, Taiwan Alpha Company)

To measure the motility at end organ, we selected a type of commercially available capacitive strain sensor made by Taiwan Alpha company. [Purchase location here] (https://www.mouser.com/ProductDetail/Alpha-Taiwan/EC100-N-421-A01?qs=A6eO%252BMLsxmSLU5nXtf%2FWPg%3D%3D).

![Picture1](https://github.com/CARSSCenter/Admin/assets/6801113/2ffeccfa-592e-4f3a-9624-fb1277a39845)
![Picture2](https://github.com/CARSSCenter/Admin/assets/6801113/b341640a-8a87-46cf-99c4-82d290f251c3)
![Picture3](https://github.com/CARSSCenter/Admin/assets/6801113/e6246bbd-d388-4cdd-81f6-40bc13b6c5ee)
![Picture4](https://github.com/CARSSCenter/Admin/assets/6801113/b4019ee1-19be-4f24-a01b-81cd08fff8cf)

### Initial tensile test results of the capacitive strain sensor:
* Gauge factor (GF=  (∆C/C_0)/ε  ) ≈1
* Degree of hysteresis: 1.30% at 75% strain. 

![Picture5](https://github.com/CARSSCenter/Admin/assets/6801113/308a15a5-addf-430e-b4e2-b865ed643a52)
![Picture6](https://github.com/CARSSCenter/Admin/assets/6801113/4a459e69-72a0-4cd2-a7f4-0f63de99a051)


## 2. Fabrication steps of stretchable encapsulation for the strain sensor
### Step 1: Pre-stretching the strain sensor
Equipment: custom-made stretcher machine
1.	Fix both ends of the strain sensor on the stretcher machine’s fixture points. 
2.	Displace the stretcher machine and stretch the strain sensor to ~70% strain. 
3.	Fix the stretcher machine’s displacement.

### Step 2: Parylene coating
Material: Parylene C dimer
Equipment: Parylene PVD coating machine
1.	Clean the strain sensor’s surface and cover its connector using tapes.
2.	Place the stretcher with the strain sensor into the Parylene coating machine.
3.	Deposit ~3.2 μm of Parylene C (6.5g according to our previous records) on the strain sensor’s surface. 

### Step 3: Forming wrinkled encapsulation layer and connector encapsulation
1.	After taking out the stretcher with the strain sensor from the parylene coater, slowly loosen the fixtures that hold the sensor’s two ends to gradually release the sensor. The parylene layer, which is flat during the sensor’s stretched state, quickly buckles into wrinkles as the sensor shrinks back to its original length.
2.	Connect two signal cables to the sensor’s connector, then apply epoxy to seal the remaining gaps around the connector. 

![Picture7](https://github.com/CARSSCenter/Admin/assets/6801113/9a71396a-cf94-4029-8216-c48dabc32cc0)

## 2. Testing the encapsulated strain sensor
3.1 Tensile test results of the capacitive strain sensor after coating Parylene encapsulation:

![Picture8](https://github.com/CARSSCenter/Admin/assets/6801113/27333a68-3182-4b92-88d3-e4dfec81ef39)

3.2 Initial encapsulation test:
Material: 0.01 M, 1L PBS solution
Equipment: LCR meter and temperature probe. 
Note: the sensor was completely submerged in the PBS solution. Only the wire heads are above the solution for capacitance measurement. To verify the sensor’s functionality, the sensor was stretched manually every day to see if the capacitance value can still go back to its original values after stretching. 

![Picture9](https://github.com/CARSSCenter/Admin/assets/6801113/6637f49f-84a8-4518-a024-56fea978bc37)
![Picture10](https://github.com/CARSSCenter/Admin/assets/6801113/dfab6937-88fc-4323-bb7a-889c8b613b32)
![Picture11](https://github.com/CARSSCenter/Admin/assets/6801113/e536cb44-3997-474d-9932-ab2a3664c168)
![Picture12](https://github.com/CARSSCenter/Admin/assets/6801113/af582809-bacf-495d-bd33-e798f425281a)
