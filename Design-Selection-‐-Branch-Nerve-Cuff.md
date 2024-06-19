This page describes the design choices for the microfabricated cuff electrode. The lead (developed by Med-Ally) and insertion tool are not included here.

## Design Requirements
1. All materials must be biocompatible and have a history of chronic in vivo use
2. Cuff must fit a target nerve of 0.5-1.0 mm diameter
3. Cuff must wrap at least 1.5x around nerve diameter
4. Cuff must be self-sizing (within ranges below)
   * Small size: 0.5-0.8 mm diameter
   * Large size: 0.7-1.0 mm diameter
5. Electrodes must be spaced to allow for efficient stimulation
6. Electrodes and traces must be sized to allow for typical stimulation parameters (based on vagus nerve stimulation values)

To achieve each of these requirements, the following design decisions were made:

## Material Selection
The microfabricated cuff is made of Parylene C as the backbone and insulation material and platinum as the conductive material. Both materials are compatible with existing, well-established microfabrication techniques, are biocompatible, and have been used extensively in chronic implants. The overall thickness of the Parylene C is 10-12 microns to prevent cracking when formed to the cuff shape. The Med-Ally leads (as used for all other sensors and electrodes) are made entirely of biocompatible materials and are attached to the microfabricated cuff either using a welding/bonding process (which does not add any additional material) or using biocompatible silver epoxy (Epo-TEK MED H20E). The connection point is insulated with medical grade silicone or epoxy.

## Electrical Design
### Electrode Dimensions
Helical electrodes and circumferential electrodes were considered. The electrode height (see figure below) for each cuff size was selected to allow the electrode to wrap 1.5 times around the largest nerve diameter in the size range. For helical electrode designs, the angle of the electrode was selected to ensure the cuff did not overlap itself (electrode turn gap > 0 in the figure below) when wrapped around any nerve diameter in the size range. The electrode width was defined by stimulation requirements (described later in this section). 

![Cuff design 1](https://github.com/CARSSCenter/Admin/assets/124087207/d49def71-a959-4d52-8d0b-6912001d1810)

### Electrode Spacing
The distance between electrodes was set based on recommendations from experts in the field, literature on ideal electrode spacing, and geometry of existing larger cuff electrodes. In general, the ideal distance between electrodes is proportional to nerve diameter, so the electrode spacing found in the existing Liva Nova cuff (9 mm spacing for 2 mm diameter nerve) was scaled down to fit the target nerve diameters for the microfabricated cuff (3 mm spacing for 0.5-0.8 mm diameter nerve; 4 mm spacing for 0.7-1.0 mm diameter nerve).

### Electrode Size
The surface area of the electrodes was dictated by charge injection limits and desired stimulation parameters. Based on typical VNS stimulation parameters (resulting in maximum 1.00 µC charge per phase), a charge storage capacity of 100 μC/cm<sup>2</sup>, and a safety factor of 1.5, the required electrode area was calculated to be 1.5 mm<sup>2</sup>

Charge storage capacity can be increased with surface treatments such as roughening, electroplating, or deposition of conductive polymers if the application requires it.

### Electrode Shape
Rather than using one large rectangular electrode, an array of closely packed, shorted microelectrodes was used. This prevents the high likelihood of cracking in the large electrode area during handling or stimulation by reducing the size of the large metal area and adding open areas in the electrode where the top and bottom Parylene layers can adhere to each other.

![Cuff design 2](https://github.com/CARSSCenter/Admin/assets/124087207/86bb59d3-b0e6-4291-b644-aad02f1934bc)

Based on the required electrode area of 1.5 mm<sup>2</sup>, this equates to at least 48 x 200 µm microelectrodes.

For helical electrodes, a width of 3 and 4 microelectrodes (small and large sizes) was selected as it allows for a moderate helix angle (55°) without any electrode overlap at the smallest nerve size and produces sufficient electrode area when wrapped ~1.5x around the nerve. 
* Small cuff (0.5-0.8 mm dia): 3x18 200 μm microelectrodes (1.70 mm<sup>2</sup> total area)
* Large cuff (0.7-1.0 mm dia): 4x22 200 μm microelectrodes (2.77 mm<sup>2</sup> total area)

For circumferential electrodes, the minimum nerve circumference dictated the electrode layout (electrodes were wider due to the overlapping arms of the electrodes blocking part of the stimulation area).
* Small cuff (0.5-0.8 mm dia): 9x14 200 μm microelectrodes (1.70 mm2 total area, ~1.56 mm<sup>2</sup> contact area with smallest nerve)
* Large cuff (0.7-1.0 mm dia): 6x18 200 μm microelectrodes (3.39 mm2 total area, ~1.60 mm<sup>2</sup> area in contact with smallest nerve)

### Trace Width
The minimum allowable trace width (to prevent overheating) was dictated by maximum current requirements and calculated using a PCB trace width calculator (with formulas sourced from IPC-2221). A total minimum trace width of 72 µm was calculated (from parameters: 4.2 mA, 200 nm trace thickness, 10 °C rise at 37 °C ambient temperature). Four connected, parallel 36 µm traces with intermittent bridges between them are used to maintain device flexibility and add in a safety factor of 2, still with sufficient width if two traces are broken.

## Mechanical Design
### Self-Sizing Property
The backbone material, Parylene C, is a thermoplastic polymer, allowing it to be thermoformed and permanently hold a 3D shape. Parylene C is also flexible, allowing it to be manually and temporarily flexed out of its formed shape. The microfabricated cuff electrode is thermoformed into a cuff shape matching the smallest diameter in the corresponding size range (i.e. 0.5 mm for small, 0.7 mm for large). After thermoforming, the cuff can be manually expanded to a larger size, then closes back to its original size when released. When expanded and placed on the nerve (with diameter greater than or equal to the cuff), the cuff closes until it contacts the nerve.

### Backbone and Cable Shape
There are numerous mechanical designs which would meet the device requirements. Several experts in the field stated no preference on backbone and electrode shape for surgical, anatomical, or electrochemical considerations. To select a mechanical design, several designs were fabricated and tested to determine the best option for fabrication, surgical handling, and potential failure modes. A fabrication and simulated implantation protocol was used to select the best design ([design selection summary](https://github.com/CARSSCenter/OpenNerve/tree/main/Parylene%20Cuff%20Electrode/Design)).

## Final Designs

CAD files (3D model and 2D mask layout) are available in the [Design](https://github.com/CARSSCenter/OpenNerve/tree/main/Parylene%20Cuff%20Electrode/Design) folder.

### I-shaped (tilted, opposite) with u-turned tail
Small Size: 
![B3- sm](https://github.com/CARSSCenter/Admin/assets/51340714/79f34fa9-2a81-482d-8bbd-2cc7b8039cd2)
![B3- sm tf](https://github.com/CARSSCenter/Admin/assets/51340714/8df37a89-f6eb-4110-99ee-2204dd59c06c)

Large Size:
![B3- lg](https://github.com/CARSSCenter/Admin/assets/51340714/4a9ebaec-25c5-46eb-8f19-3839d1fb4cd7)
![B3- lg tf](https://github.com/CARSSCenter/Admin/assets/51340714/4fabd4bc-2c28-45a3-809a-5d03fc6ae8df)

### Full cuff with u-turned tail
Small Size:
![E3- sm](https://github.com/CARSSCenter/Admin/assets/51340714/2797842e-a3b0-4a79-ab6a-d6c3e3f812a6)
![E3- sm tf](https://github.com/CARSSCenter/Admin/assets/51340714/749668d3-0153-495c-836e-68cc3ad58c23)

Large Size:
![E3- lg](https://github.com/CARSSCenter/Admin/assets/51340714/73b51d3a-45de-44e0-9d8d-9f9fdcfc77d1)
![E3- lg tf](https://github.com/CARSSCenter/Admin/assets/51340714/9ce02064-fed3-4954-84a1-27d1c4ab28c1)

## Testing
A battery of tests will be used to ensure the parts are working as designed on the benchtop and in vivo. Detailed testing plans will be developed in Y2, but the section below outlines the tests that will be included.

### Visual Inspection
* Optical microscopy
* Electron microscopy

### Mechanical Testing
* T-peel testing (adhesion strength)
* Motion of nerves
   * Nerve phantom in matrix on shaker table
* Nerve compression
   * Requirements: <20 mm Hg pressure (chronic), <80 mm Hg pressure (acute)

### Electrical Testing
* Identify defects (shorts/cracks)
* Leakage (insulation integrity)

### [Electrochemical Testing](https://github.com/CARSSCenter/OpenNerve/blob/main/Parylene%20Cuff%20Electrode/Testing/Electrochemical%20Testing%20Summary.pdf)
Electrochemical impedance spectroscopy (EIS) and cyclic voltammetry (CV) were performed to characterize electrode characteristics. 1kHz impedance was measured at 200-500 Ohms, and charge storage capacity was measured at 1.5-3 mC/cm2. See link above for full testing report.

### [Accelerated Lifetime Testing](https://github.com/CARSSCenter/OpenNerve/blob/main/Parylene%20Cuff%20Electrode/Testing/Lifetime%20Testing%20Protocol%20(Rev%201).pdf)
The cuffs are currently undergoing accelerated lifetime testing. Tests involve soaking in phosphate-buffered saline (PBS) at 50C, for a 2.46x acceleration factor. During testing, electrodes are subject to continuous biphasic stimulation at 0.5mA, 1.5ms pulse width, 50Hz. See link above for the full testing protocol.