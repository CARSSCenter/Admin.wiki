Revised 22 June 2023

This document describes the design choices for the microfabricated cuff electrode. The lead (developed by Med-Ally) and insertion tool are not included in this document.
The document begins with design requirements and decisions made based on those requirements, follows with detailed mechanical design options and the selection process, and ends with an outline of planned testing (which will be further developed in Y2).

## Design Requirements
The following design requirements were set for the microfabricated cuff design:
1.	All materials must be biocompatible and have a history of chronic in vivo use
2.	Cuff must fit a target nerve of 0.5-1.0 mm diameter
3.	Cuff must wrap at least 1.5x around nerve diameter
4.	Cuff must be self-sizing (within ranges below)
a.	Small size: 0.5-0.8 mm diameter
b.	Large size: 0.7-1.0 mm diameter
5.	Electrodes must be spaced to allow for efficient stimulation
6.	Electrodes and traces must be sized to allow for typical stimulation parameters (based on vagus nerve stimulation values)
To achieve each of these requirements, the following design decisions were made:
### 1.1	MATERIAL SELECTION
The microfabricated cuff is made of Parylene C as the backbone and insulation material and platinum as the conductive material. Both materials are compatible with existing, well-established microfabrication techniques, are biocompatible, and have been used extensively in chronic implants. The Med-Ally leads (as used in all NESTs and described in NEST 3) are made entirely of biocompatible materials and are attached to the microfabricated cuff either using a welding/bonding process (which does not add any additional material) or using biocompatible silver epoxy (Epo-TEK MED H20E). The connection point is insulated with medical grade silicone or epoxy.
### 1.2	CUFF DIMENSIONS
Helical electrodes and circumferential electrodes were considered. The electrode height (see figure below) for each cuff size was selected to allow the electrode to wrap 1.5 times around the largest nerve diameter in the size range. For helical electrode designs, the angle of the electrode was selected to ensure the cuff did not overlap itself (electrode turn gap > 0 in the figure below) when wrapped around any nerve diameter in the size range. The electrode width was defined by stimulation requirements (described later in this section). 

![Cuff design 1](https://github.com/CARSSCenter/Admin/assets/124087207/d49def71-a959-4d52-8d0b-6912001d1810)


### 1.3	SELF-SIZING PROPERTY
The backbone material, Parylene C, is a thermoplastic polymer, allowing it to be thermoformed and permanently hold a 3D shape. Parylene C is also flexible, allowing it to be manually and temporarily flexed out of its formed shape. The microfabricated cuff electrode is thermoformed into a cuff shape matching the smallest diameter in the corresponding size range (i.e. 0.5 mm for small, 0.7 mm for large). After thermoforming, the cuff can be manually expanded to a larger size, then closes back to its original size when released. When expanded and placed on the nerve (with diameter greater than or equal to the cuff), the cuff closes until it contacts the nerve.
### 1.4	ELECTRODE SPACING
The distance between electrodes was set based on recommendations from experts in the field, literature on ideal electrode spacing, and geometry of existing larger cuff electrodes. In general, the ideal distance between electrodes is proportional to nerve diameter, so the electrode spacing found in the existing Liva Nova cuff (9 mm spacing for 2 mm diameter nerve) was scaled down to fit the target nerve diameters for the microfabricated cuff (3 mm spacing for 0.5-0.8 mm diameter nerve; 4 mm spacing for 0.7-1.0 mm diameter nerve).
### 1.5	ELECTRODE SIZE
The surface area of the electrodes was dictated by charge injection limits and desired stimulation parameters. Based on research summarized below, a charge storage capacity of 100 μC/cm2 was used to calculate required electrode surface area. If this is not achieved with bare thin film Pt, electrode size can be later increased or charge storage capacity can be increased with surface treatments such as roughening, electroplating, or deposition of conductive polymers.
* Typical stimulation parameters for VNS
   * 0.5-4.2 mA at 100 μs [1]
   * 1.25-2.25 mA at 250 μs [2]
   * 0.3-2.4 mA at 300 μs [1]
   * 0.2-2.0 mA at 500 μs [1] 
   * Maximum allowable stimulation for LivaNova VNS: 3.5 mA, 1000 μs [3], [4]
* Charge injection capacity for platinum
   * Foil
      * 35-200 μC/cm2 [5]
      * 50-100 μC/cm2 at 0.2 ms (charge balanced biphasic) [6]
   * Thin film
      * 170 μC/cm2 at 0.2 ms [7]
      * 260 μC/cm2 at 0.75-1.0 ms [7]
* Charge injection limits for tissue
   * 50-100 μC/cm2 [internal recommendation]
   * Shannon limit - dependent on electrode area [8] 
      * 200 μm circular electrode: 317 μC/cm2
      * 600 μm x 2000 μm rectangular electrode: 51 μC/cm2
### 1.6	ELECTRODE SHAPE
Rather than using one large rectangular electrode, an array of closely packed, shorted microelectrodes was used. This prevents the high likelihood of cracking in the large electrode area during handling or stimulation by reducing the size of the large metal area and adding open areas in the electrode where the top and bottom Parylene layers can adhere to each other.

![Cuff design 2](https://github.com/CARSSCenter/Admin/assets/124087207/86bb59d3-b0e6-4291-b644-aad02f1934bc)

Based on the typical VNS parameters listed in the previous paragraph and a charge storage capacity of 100 μC/cm2, the required electrode area and number of subelectrodes was calculated:

VNS Stimulation   Parameters | Charge Per Phase | Required Electrode   Area | Number of   Microelectrodes
-- | -- | -- | --
Amplitude | Pulse Width | 200 µm Diameter | 300 µm Diameter
4.2 mA | 100 µs | 0.42 µC | 0.42 mm2 | 14 | 6
2.25 mA | 250 µs | 0.56 µC | 0.56 mm2 | 18 | 8
2.4 mA | 200 µs | 0.72 µC | 0.72 mm2 | 23 | 11
2.0 mA | 500 µs | 1.00 µC | 1.00 mm2 | 32 | 15

The maximum values (italicized) were used to select the number of microelectrodes, and a safety factor of at least 1.5 was used.
For helical electrodes, a width of 3 and 4 microelectrodes (small and large sizes) was selected as it allows for a moderate helix angle (55°) without any electrode overlap at the smallest nerve size and produces sufficient electrode area when wrapped ~1.5x around the nerve. 
* Small cuff (0.5-0.8 mm dia): 3x18 200 μm microelectrodes (1.70 mm2 total area)
* Large cuff (0.7-1.0 mm dia): 4x22 200 μm microelectrodes (2.77 mm2 total area)
For circumferential electrodes, the minimum nerve circumference dictated the electrode layout (electrodes were wider due to the overlapping arms of the electrodes blocking part of the stimulation area).
* Small cuff (0.5-0.8 mm dia): 9x14 200 μm microelectrodes (1.70 mm2 total area, 1.56 mm2 contact area with smallest nerve)
* Large cuff (0.7-1.0 mm dia): 6x18 200 μm microelectrodes (3.39 mm2 total area, ~1.60 mm2 area in contact with smallest nerve)
### 1.7	TRACE WIDTH
The minimum allowable trace width (to prevent overheating) was dictated by maximum current requirements and calculated using a PCB trace width calculator (with formulas sourced from IPC-2221). A total minimum trace width of 72 µm was calculated (from parameters: 4.2 mA, 200 nm trace thickness, 10 °C rise at 37 °C ambient temperature). Four connected, parallel 36 µm traces with intermittent bridges between them are used to maintain device flexibility and add in a safety factor of 2, still with sufficient width if two traces are broken.

## Mechanical Design Options
There are numerous mechanical designs which would meet the device requirements. Several experts in the field stated no preference on backbone and electrode shape for surgical, anatomical, or electrochemical considerations. To select a mechanical design, several designs were fabricated and tested to determine the best option for fabrication, surgical handling, and potential failure modes. The design options are described in this section; details on the fabricated designs and testing protocol is described later in this document.
The microfabricated cuff has three regions: the backbone, the tail, and the lead. As shown in the image below, the backbone is the main body of the device which holds the electrodes and forms the cuff architecture, the tail extends from the backbone and connects the electrodes to the lead with insulated traces, and the lead attaches to the traces at the end of the tail at the lead attachment point.


![Cuff design 3](https://github.com/CARSSCenter/Admin/assets/124087207/2c42fa9a-7cfa-4d49-91cf-546c67e841f8)

_Note: In all images in the remainder of this section, the shape of the flat electrode array (as it is fabricated) is shown on the left, and the electrode array after thermoforming into shape is shown on the right. Only the Parylene is shown in these images, the electrodes are not drawn in._


### 2.1	PARYLENE BACKBONE DESIGNS
The Parylene backbone is the main part of the device which supports the electrodes. It is microfabricated in a flat configuration on a carrier wafer and then thermoformed into the cuff shape. The considered designs are shown here with basic notes pointing out their main features.
Note: the images in this section only show the backbone portion of the device, not the tail portion.
2.1.1	Design A: U-Shaped
Design A not considered for final design
* Dual helical cuff (opposite directions)
   * Similar to design B, but with center Parylene bridge at the bottom of the electrodes
2.1.2	Design B: I-Shaped (tilted, opposite)
* Dual helical cuff (opposite directions)
* 360°+ electrode coverage over a ~1.5-3 mm span (single helical cuff width)
  
![Cuff design 4](https://github.com/CARSSCenter/Admin/assets/124087207/32571620-ffe9-40fe-83ae-333960b2a197)
![Cuff design 5](https://github.com/CARSSCenter/Admin/assets/124087207/411e364c-cd26-441a-b06f-67afd47aaa2b)


2.1.3	Design C: I-Shaped (tilted, same)
* Dual helical cuff (same direction)
* 360°+ electrode coverage over a ~1.5-3 mm span (single helical cuff width)
  
![Cuff design 6](https://github.com/CARSSCenter/Admin/assets/124087207/59f22a83-421a-41e3-ad70-84febd1f6048)
![Cuff design 7](https://github.com/CARSSCenter/Admin/assets/124087207/2f36a3b8-213e-426f-a034-6041c4535806)

2.1.4	Design D: I-shaped (straight)
* Dual circumferential cuff
* ~335° electrode coverage over a ~0.5-1 mm span (electrode width)

![Cuff design 8](https://github.com/CARSSCenter/Admin/assets/124087207/850b4cf2-f5f0-4fd5-9980-a4cb64a58ab5)
![Cuff design 9](https://github.com/CARSSCenter/Admin/assets/124087207/bfb14173-9bb0-4030-ae3d-25c7b38977d1)

  
2.1.5	Design E: Full cuff
* Single circumferential cuff with 2 isolated electrodes
* ~355° electrode coverage over a ~0.5-1 mm span (electrode width)

![Cuff design 10](https://github.com/CARSSCenter/Admin/assets/124087207/1551dc75-ba14-4d29-a740-97400eec2daf)
![Cuff design 11](https://github.com/CARSSCenter/Admin/assets/124087207/d2bc3d19-46e0-495c-a480-c098167da0ad)

  
### 2.2	CABLE ROUTING DESIGNS
To connect the electrodes to the lead, a tail must be attached to the backbone to connect metal traces from each electrode to a bondpad which connects to the lead. The tail must have some length (~2 cm) and slack to allow for motion during the implantation procedure and any motion of the nerve relative to the point where the lead is anchored. The considered tail options are listed here with some potential issues and advantages.
Note: All cable options are shown on backbone design B, but can be applied to any design
2.2.1	Tail 1: End
Tail 1 not considered for final design
* Tail extending straight from one end
* No strain relief or slack
2.2.2	Tail 2: Centered
* Any torque on tail will be centered on cuff
* Difficult to implement with fins or full cuff designs

![Cuff design 12](https://github.com/CARSSCenter/Admin/assets/124087207/eeafd06e-cacb-486d-ad87-1dee8406f675)
![Cuff design 13](https://github.com/CARSSCenter/Admin/assets/124087207/1380b3a4-dc76-4d0c-8d1c-4cd795b47667)

2.2.3	Tail 3: U-turn
* Prevents torque by adding more slack (service loop)

![Cuff design 14](https://github.com/CARSSCenter/Admin/assets/124087207/2264e2ee-abd7-4cf4-a441-4931abcaefb2
![Cuff design 15](https://github.com/CARSSCenter/Admin/assets/124087207/2823a417-17d6-4052-8528-cb63c3dbbda1)
)


   
2.2.4	Optional Serpentine Strain Relief
* Auxetic structure to allow stretching
* Could be added at any point in the tail

![Cuff design 16](https://github.com/CARSSCenter/Admin/assets/124087207/37d94b45-2865-462e-879c-e2c43d338e07)
![Cuff design 17](https://github.com/CARSSCenter/Admin/assets/124087207/69df67aa-f622-464a-bb77-29efb0b172cc)


  
### 2.3	NERVE INSULATION
Insulation of the nerve between the electrodes is critical to constrain the electric field during stimulation. Insulation can be done either with Parylene (fabricated with the rest of the cuff) or PDMS (either a separate cuff added at the end or molded onto the Parylene backbone). Several options (listed here) were considered for nerve insulation.
2.3.1	Solid Parylene
* Design E: Full cuff

![Cuff design 18](https://github.com/CARSSCenter/Admin/assets/124087207/92e4bc9b-38d5-41b5-b517-9cdf58632779)
![Cuff design 19](https://github.com/CARSSCenter/Admin/assets/124087207/13fe453d-ef0d-4150-9b10-61a0ab339396)


    
2.3.2	Parylene Fins
* Designs A-D: Parylene fins added between electrodes
* More mechanically flexible than solid Parylene cuff
* E-field leakage between the fins

![Cuff design 20](https://github.com/CARSSCenter/Admin/assets/124087207/3d106b8a-b43b-48fb-a227-932ac3e7d6b7)
![Cuff design 21](https://github.com/CARSSCenter/Admin/assets/124087207/a852506f-6f72-44de-877d-feca64fee8e1)


  
2.3.3	PDMS Insulation
* Separate molded PDMS cuff (can be attached to Parylene or added separately after implantation)
* PDMS can be solid (with any Parylene design) or with fins (with designs A-D)
* E-field leakage if fins are used

## Mechanical Design Selection
### 3.1	DESIGNS TO TEST
The large number of design combinations could not be exhaustively tested, so a subset of 8 designs which spanned all backbone shapes, tails, and other features were selected. Designs are numbered using the following component labels (crossed out designs were not considered):

Backbone | Tail | Other   Feature
-- | -- | --
(A)   U-shaped | (1)   End | (s)   serpentine strain relief
(B)   I-shaped (tilted/opposite) | (2)   Centered | (f) fins
(C)   I-shaped (tilted/same) | (3)   U-turn | (-)   none
(D)   I-shaped (straight) |   |  
(E)   Full cuff |   |  

The following designs were tested:
* B2-: I-shaped/tilted/opposite, centered tail
* B2s: I-shaped/tilted/opposite, centered tail with serpentine
* C2-: I-shaped/tilted/same, centered tail
* C3-: I-shaped/tilted/same, u-turn tail
* D2-: I-shaped/straight, centered tail
* D2f: I-shaped/straight with fins, centered tail
* D3f: I-shaped/straight with fins, u-turn tail
* E3-: Full cuff, u-turn tail
To evaluate backbone shape, compare: B2- vs. C2- vs. D2- vs. E3-
To evaluate tails, compare: C2- vs C3- and D2f vs D3f
To evaluate serpentine strain relief, compare: B2- vs B2s
To evaluate fins, compare: D2- vs D2f
### 3.2	DESIGN SELECTION PROTOCOL
The following testing protocol was used to rank each design and each component. 6 parts for each design were tested (n=6). Steps that may improve with repetition (fixturing for thermoforming, implanting) were tested in varying order for each iteration. Tests which were recorded and scored are labeled and bolded within the protocol.

3.2.1	Thin Film Fabrication

1.	Fabricate dummy parts (no metal) using standard thin film processing
2.	Using varying base layer annealing conditions (impacts the curvature of the device prior to thermoforming)

a.	60, 100, and 150 °C

b.	Two parts for each annealing condition (total n=6) were processed in all remaining steps

3.2.2	Thermoforming

1.	Release the parts from the carrier wafer
2.	Fixture into a 0.5 mm cuff and thermoform at 200 °C for 12 hours

a.	Test 1 (Fabrication Difficulty): Record the amount of time required to release the device from the wafer and fixture for thermoforming

i.	A single trained operator thermoformed all parts within each annealing group to prevent data errors from variability between operators

ii.	Captures if any device geometries are difficult to work with

3.	Remove parts from fixture

3.2.3	Visual Inspection

1.	Inspect parts using a stereoscope (best magnification to visualize the full device - same scope and magnification was used for all devices)
2.	Test 2a (Post-Thermoform Inspection - Shape): Calculate the fabrication yield for all devices of a given design, where devices that do not hold the fixtured shape are failures
   * Determines if any geometries are prone to thermoforming shape failures
3.	Inspect parts using a 10x microscope at each of the inspection points shown below

![Cuff design 22](https://github.com/CARSSCenter/Admin/assets/124087207/b58b5a0b-c634-49c3-a810-a95d45f4cbfe)

 
4.	Test 2b (Post-Thermoform Inspection - Cracking): Count the total length of cracks in the Parylene in a 0.25x0.25 mm square area at each inspection point
   * Determines if any geometries are more prone to cracking during fabrication and at what location cracks are more common
   * Balances any errors in test 1 (i.e. if a part is fixtured quickly but badly, the good score in test 1 will be balanced by a bad score in test 2)

3.2.4	Evaluate Opening Force

1.	Fixture parts with one end of cuff secured to load cell and one end secured to a micrometer stage
2.	Use wires to fixture parts such that the cuff is able to open and close as it will in the implantation tools
3.	Adjust the micrometer such that the cuff is opened to a 0.5 mm width (the thermoformed size) where the opening force is zero
4.	Expand the cuff using the micrometer to 0.8, 1.2, 1.6, and 2.4 mm
5.	Test 3a (Opening Force - Preliminary): Measure the force required to open the cuff to each of the listed micrometer readings
   * Proxy for cuff pressure measurements (pressure measurement setup not available at the time of testing)
6.	Return the cuff to its closed form (0.5 mm), open to 2.4 mm, then close to 0.5 mm; repeat 18x (including the first measurement, this will be 19 cycles)
7.	Expand the cuff using the micrometer (20th cycle) to 0.8, 1.2, 1.6, and 2.4 mm
8.	Test 3b (Opening Force - Cycled): Measure the change in force required to open the cuff to each of the listed micrometer readings as compared to the first cycle
a.	Proxy for cuff pressure measurements (pressure measurement setup not available at the time of testing)

3.2.5	Implant Cuff

1.	Mount cuff onto an interim implantation tool (tweezers modified with wires)

a.	Place cuff on flat surface

b.	Close tweezers and thread tweezer tips into the center of the cuff

c.	Open tweezers and align over nerve

d.	Lower tweezers and close below the nerve, placing cuff

e.	Retract tweezers out of cuff, open, and pull away from nerve

f.	Adjust cuff (if needed) to close snugly around nerve

2.	“Implant” (place) cuff onto a dummy nerve
   * For the dummy nerve, use a wet/overcooked rice noodle ~0.7-0.9 mm in diameter
   * Hold dummy nerve between two supports suspended 1 mm above a flat surface to simulate allowable space during surgery
3.	Test 4 (Implantation Difficulty): Rank the devices from least to most difficult to implant
* _Note: The initial plan was to record the time required to implant the device, however timing was not consistent with the interim implantation tool, so a ranked qualitative comparison was used instead – see Appendix for details on testing_
* _Note: This test was only performed on one set of devices – it did not accurately represent implantation difficulty because the surgical tool has not yet been developed and the interim tool was not consistent in use_
   * Will capture if any device geometries are relatively more difficult to implant
   * A single trained operator performed the simulated implant on all parts within each annealing group to prevent data errors from variability between operators

3.2.6	Simulate Body Movement

1.	Simulate stress on device during surgery by pulling tail perpendicular and parallel to the nerve
2.	Simulate stress on device during body movement by stretching the nerve along and perpendicular to its length
3.	Test 5 (Cuff Movement): Measure the distance the cuff moves during the simulated stress
* _Note: Due to difficulties in performing test 4, cuff movement was observed qualitatively instead of quantitatively; quantitative measurements will be taken with future device generations once a more reliable surgical tool has been developed_
* _Note: This test was only performed on one set of devices due to the constraint with the implantation tool described under test 4_
   * Determines if any device geometries are prone to shifting out of place during or after implantation

3.2.7	Repeat Visual Inspection

1.	Test 6a (Post-Implantation Inspection - Shape): Calculate the shape yield for all devices of a given design, where devices that do not hold the fixtured shape are failures
   * Determines if any geometries are prone to shape failures during surgical handling
2.	Test 6b (Post-Implantation Inspection - Cracking): Count the total length of cracks in the Parylene in a 0.25x0.25 mm square area at each inspection point, and subtract the initial inspection length from test 2b
   * Determines if any geometries are more prone to cracking during surgical handling

3.2.8	Failure Testing

1.	Mount cuff on nerve underneath the load cell, then pull the tail end perpendicular to the nerve until failure (n=2 per design)
2.	Test 7a (Pull Failure - Perpendicular): Measure the force at failure and record the failure point
3.	Mount cuff on nerve underneath the load cell, then pull the tail end parallel to the nerve in the direction of the tail until failure (n=2 per design)
4.	Test 7b (Pull Failure - Parallel): Measure the force at failure and record the failure point
### 3.3	SCORE CALCULATIONS
TBD
