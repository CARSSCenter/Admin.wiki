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
○	Maximum allowable stimulation for LivaNova VNS: 3.5 mA, 1000 μs [3], [4]
●	Charge injection capacity for platinum
○	Foil
	35-200 μC/cm2 [5]
	50-100 μC/cm2 at 0.2 ms (charge balanced biphasic) [6]
○	Thin film
	170 μC/cm2 at 0.2 ms [7]
	260 μC/cm2 at 0.75-1.0 ms [7]
●	Charge injection limits for tissue
○	50-100 μC/cm2 [internal recommendation]
○	Shannon limit - dependent on electrode area [8] 
	200 μm circular electrode: 317 μC/cm2
	600 μm x 2000 μm rectangular electrode: 51 μC/cm2
### 1.6	ELECTRODE SHAPE
Rather than using one large rectangular electrode, an array of closely packed, shorted microelectrodes was used. This prevents the high likelihood of cracking in the large electrode area during handling or stimulation by reducing the size of the large metal area and adding open areas in the electrode where the top and bottom Parylene layers can adhere to each other.
 

