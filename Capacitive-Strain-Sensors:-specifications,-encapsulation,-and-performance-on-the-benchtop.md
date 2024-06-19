Fabrication and testing of strain sensors for long term in-vivo use is ongoing. This page represents the current project status as of 19 June 2024.

## Design and Fabrication
We fabricated our own parallel-plate capacitive strain sensor by using silicone elastomer (Ecoflex-0031, Smooth-On) and multiwalled carbon nanotubes (MWCNT) (US4306, US Nanoresearches). The two spray-coated MWCNT layers and a layer of Ecoflex between them create the parallel-plate capacitor and can remain functional at large strain, which are encapsulated by another two layers of Ecoflex at the top and bottom. Two polyimide (PI) stiffening layers are bonded to the sensor’s top and bottom surfaces near the contact pads, which provide a rigid platform for a pair of crimp connectors to interface between the MWCNT layers and external wires. After connecting the wires, the connectors are then encapsulated by a medical-grade epoxy (EpoTek OG116-31 or EpoTek 301). 

To fully encapsulate the strain sensor with Parylene C while maintaining high stretchability, we developed a wrinkled encapsulation layer using mechanical buckling assembly. Below are the detailed steps:
* Step 1: Pre-stretch the strain sensor at 90% strain on a custom-made stretcher.
* Step 2: Place the pre-stretched sensor in the parylene coater and deposit ~2.5 um Parylene C.
* Step 3: Release the sensor’s strain after the deposition. The parylene layer wrinkles due to local compressive buckling.

![Strain1](https://github.com/CARSSCenter/Admin/assets/124087207/85e09f4a-9b5b-4d7d-93ed-c42c641ade90)
![Strain2](https://github.com/CARSSCenter/Admin/assets/124087207/cba5d46b-05d4-42f5-b9a7-b5fd8e502cac)

## Specifications, Encapsulation, and Performance on Benchtop Test Setup

### Major Activities 
In this year, we switched from commercial strain sensors to custom-made strain sensors and developed our own fabrication method. We tested the performance of the strain sensor with wrinkled parylene and assessed the encapsulation quality through thermally accelerated aging tests. Additionally, we customized sensor geometries and materials for specific implant applications.

### Specific Objectives 
* Develop the fabrication method to build custom strain sensors with stretchable and biocompatible materials. 
* Established a technique to deposit a stretchable encapsulation layer based on wrinkled parylene and investigated its effect on the strain sensor’s parameters, including gauge factor, strain range, Young's modulus, and water vapor transmission rate.
* Customized sensor geometries and materials for specific implant applications, including studies involving rats and sheep.
* Construct two benchtop test setups: one for cyclic stretching with accelerated aging and another to mimic the implant environment using a phantom organ. 
* Aim to achieve 6-month-equivalent lifespan through thermally accelerated aging test. 
 
### Significant Results 
Characterization of the custom-made strain sensor: Through the tensile tests, we found the sensor with wrinkled parylene layer can be stretched up to 50% strain. The wrinkled parylene layer increased the gauge factor (GF) from 1 to 2, and the capacitance responses had minimal hysteresis. As for the silicone materials used in the sensor, we tested Ecoflex 0031 and Dragon Skin 10, and the Young’s modulus values (<25% strain) after forming wrinkled parylene are 240 kPa and 360 kPa, respectively. 

![Strain3](https://github.com/CARSSCenter/Admin/assets/124087207/6fc116e0-0356-4f53-8cf3-10870757be0f)
![Strain4](https://github.com/CARSSCenter/Admin/assets/124087207/71c25168-9b45-42da-b5d3-0e26d44937c0)


Encapsulation test: To evaluate the sensor’s encapsulation quality, we built two benchtop test setups for thermally accelerated aging tests. The first setup applies cyclic stretching to the strain sensor within a heated phosphate-buffered solution (PBS), allowing us to monitor changes in capacitance as the sensor degrades over time. [CAD files for the thermal accelerated ageing test found here](https://github.com/CARSSCenter/OpenNerve/tree/main/Physical%20Sensors/Strain%20Sensor/Strain%20Sensor%20Thermal%20accelerated%20aging%20setup%20design%203). The second setup includes a bladder phatom where the sensor is bonded to the surface. The sensor’s capacitance changes as the phantom is inflated or deflated, which mimics the urine accumulation and release in the real bladder. [CAD files for the bladder sensor are available on GitHub here](https://github.com/CARSSCenter/OpenNerve/tree/main/Physical%20Sensors/Bladder%20Ellipsoid_mold_v1).

![Strain5](https://github.com/CARSSCenter/Admin/assets/124087207/9e561126-0e14-44b5-9123-eb90c245fe11)
![Strain6](https://github.com/CARSSCenter/Admin/assets/124087207/d52de960-539d-4464-97bb-1564ea0186ca)


We applied 25% cyclic strain on a virgin sensor and a sensor with wrinkled parylene in 57°C PBS. Over a 4-day period, the gauge factor of the virgin sensor decreased 22%, and the sensor had visible swelling. Meanwhile, the gauge factor of the encapsulated sensor only decreased 5%. This proved the wrinkled parylene could provide effective protection in a liquid environment. However, after day 5, both sensors showed random capacitance spikes, which led to final failure. We think this is probably due to the leaking at the connector region. EpoTek OG116-31 was used to encapsulate the connector, but it’s too viscous and difficult to remove bubbles. We are now using EpoTek 301 with lower viscosity, which can provide better encapsulation. In addition, we also conducted a water vapor transmission test using the dry cup method. The water vapor transmission rate (WVTR) for 1 mm thick Ecoflex is 57.6 g/m2/day, while coating 2 um Parylene on the Ecoflex reduced the rate to 9.0 g/m2/day. 
![Strain7](https://github.com/CARSSCenter/Admin/assets/124087207/998bc803-b9ad-47ba-ba1e-33e007292950)


 
## Animal tests
We designed two shorter versions of strain sensors (1 cm and 3 cm) to fit the small muscles used in the rat study. During the experiment, we sutured the 1 cm strain sensor on the rat’s thigh muscle. Specifically, the sensor was placed across the vastus lateralis and abdominal muscle to sense larger tensile strain. The original goal was to use the cuff electrode from NEST 4 to stimulate the sciatic nerve and actuate the leg, so the strain sensor could capture the leg motion. But in practice, the stimulation was not successful, so we only manually swung the leg to mimic the leg motion. The extension of the vastus lateralis stretched the strain sensor and produced about 3~5% capacitance increase. There were some random spikes due to loose connectors on the PCB sensing module, which will be improved for future studies. The experiment proved our strain sensors can measure leg motions on a rat model with distinguishable signals.

![Strain8](https://github.com/CARSSCenter/Admin/assets/124087207/883744f6-5264-4cd5-9336-19d1527f96de)
![Strain9](https://github.com/CARSSCenter/Admin/assets/124087207/183c3791-d7b5-471e-bdf3-32b840eed9d1)
![StrainInVivo](https://github.com/CARSSCenter/Admin/assets/124087207/1e43f64d-c368-40a2-87da-bc34cfda1e8d)
![StrainGraphInVivo](https://github.com/CARSSCenter/Admin/assets/124087207/31062b19-a7c8-4ddb-85a4-614a4a8a8c2f)

 
### Key Outcomes
We thus conclude the following:
* The wrinkled parylene encapsulation could provide effective encapsulation in PBS while maintaining large stretchability and low modulus. However, during the aging tests, many sensors experienced sudden increases in their capacitance values, which was probably due to leaking at the connector region. We will verify their encapsulation quality. 
* The sensor can measure … on animal, however, the sensor still has large stiffness, which constrained the animal motion and limited the muscle deformation. One solution is to reduce the parylene thickness while adding a thin layer of inorganic material, such as Ti, Al2O3 or SiO2. We are still testing their encapsulation quality. 

  

 

