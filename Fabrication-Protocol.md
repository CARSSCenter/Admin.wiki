# Thin Film Fabrication Protocol - Parylene C Branch Nerve Cuff Electrodes

![Process Flow Diagram](https://github.com/CARSSCenter/Device/blob/f44510a3a62398363facdd4aafa5120f3f6c18ee/Parylene%20Cuff%20Electrode/Microfabrication/Process%20flow%20diagram.png)

## 1 Deposit Base Parylene C

### 1.1	DRYBAKE
_Note: this step should be performed immediately before Parylene deposition (step 1.2)_

Materials: 	4” prime silicon wafer(s) (double-side polished wafers are recommended to reduce bubbles/weak adhesion of Parylene to the backside of the wafer)

Equipment: 	Oven or hot plate
1. Bake wafers at 110 °C in an oven at atmosphere for at least 30 minutes (overnight ok), or on a hot plate for >5 minutes

### 1.2	DEPOSIT PARYLENE C
_Note: this step should be performed immediately after drybake (step 1.1)_

Materials: 	Parylene dimer

Equipment: 	Parylene PVD

1. Label backside of each wafer using a permanent marker with the wafer number, date, and which shelf it will be loaded on
2. Deposit 4-5 µm of Parylene C on the desired number of wafers
   * 10-12 g of dimer is typical for a batch of 12 wafers, but amount should be verified by comparing to past Parylene runs and adjusted as needed
   * 12 wafers per batch is recommended

## 2 Deposit and Pattern Metal
### 2.1	DRYBAKE
_Note: this step should be performed immediately before photoresist deposition (step 2.2)_

_Note: this step is critical for adhesion of small photoresist features (e.g. long, narrow traces)_

Equipment: 	Vacuum oven with N¬2

1. Bake wafers at 60 °C in an oven under light vacuum (35-40 cmHg) and N¬2 flow (15-20 sccm) for >15 minutes

### 2.2	DEPOSIT PHOTORESIST
_Note: this step should be performed immediately after drybake (step 2.1)_

Materials: 	5214 photoresist

Equipment: 	Spin coater,
 		Hot plate
1. Degas photoresist for 1 hour prior to spinning (open bottle and set it in the hood with the lights off)
2. Coat 2 dummy wafers in spin coater prior to coating real wafers

_Note: this step saturates the machine with photoresist and changes the atmosphere in the spinner, leading to more consistent photoresist thicknesses between wafers_

_Note: the remaining steps (2.2.3 through 2.2.6) are performed one wafer at a time; repeat the following procedure once for each wafer_

3. Blow wafer with N¬2 to remove any particles on the surface
4. Spin photoresist to ~1-2 µm thickness using the following recipe:
   * 7 s, 500 RPM, accl 8 (spreads out PR puddle)
   * 45 s, 2000 RPM, accl 8 (defines desired thickness)

_Note: If photoresist is not within the range of 1-2 µm, the speed must be re-calibrated; photoresist thickness can be measured after development (step 2.4) is complete_

5. Soft bake at 90 °C for 70 seconds
6. If photoresist is not applied correctly (e.g. if not enough photoresist is used to cover the entire wafer or a particle is stuck on the surface), remove the photoresist using the procedure in appendix C and return to step 2.1

### 2.3	EXPOSE PHOTORESIST
Equipment: 	Mask aligner, Metal mask, Hot plate, Plastic tray

1. Load metal mask into the mask aligner

_Note: all steps (2.3.2 through 2.3.7) are performed one wafer at a time; repeat the following procedure once for each wafer_

2. Load wafer into the mask aligner and center the mask pattern on the wafer
3. Expose wafer through metal mask in hard contact mode at 36.75 mJ/cm2
   * 15 mW/cm2 x 2.5 s recommended
   * Other lamp settings and timing can be used as long as the exposure dose remains the same (e.g. 12.5 mW/cm2 x 2.9 s = 36.75 mJ/cm2)
4. Bake at 110 °C for 45 seconds (image reversal bake)
5. Rest wafer for >3 minutes to cool down
6. Flood expose wafer (expose with no mask) at 225 mJ/cm2
   * 15 mW/cm2 x 15 s recommended
   * Other lamp settings and timing can be used as long as the exposure dose remains the same (e.g. 12.5 mW/cm2 x 18 s = 225 mJ/cm2)
7. Place wafer immediately into DI water bath after flood exposure for at least 2 minutes to prevent overheating

### 2.4	DEVELOP PHOTORESIST
Materials: 	340 developer

Equipment: 	Plastic trays

_Note: all steps (2.4.1 through 2.4.5) are performed one wafer at a time; repeat the following procedure once for each wafer_
1.	Develop wafer in developer bath (1:4 ratio of 340 developer to DI water) for 17 seconds with mild agitation
a.	Development time may need to be adjusted based on age of photoresist and developer and environmental conditions, but should be within the range of 16-19 seconds
2.	After development, move wafer quickly to a water bath, then flush 3x with DI water
3.	Blow dry with N2
4.	Inspect developed features under microscope and develop for additional time if needed
5.	If photoresist is not patterned correctly (e.g. if the exposure dose is not correct, if it has been overdeveloped, or it has been scratched), remove the photoresist using the procedure in appendix C and return to step 2.1

### 2.5	DESCUM WAFER
_Note: this step should be performed immediately before metal deposition (step 2.6)_

Equipment: 	RIE or Asher

1. Descum (clean) wafers in the RIE or Asher using the following recipe:
   * 100 mT, 100 W, 50 sccm O2, 5 minutes

### 2.6	DEPOSIT METAL
_Note: this step should be performed immediately after descum (step 2.5)_

Materials: 	Titanium, Platinum

Equipment: 	E-beam evaporator

1. Deposit the metal stackup (20 nm Ti (adhesion layer) + 25 nm Pt (prevents Ti/Au interaction) + 150 nm Au + 25 nm Pt) at 1.5-2 Å/s
   * Wait 30 minutes between different types of metal to allow crucible to cool down
   * Pause for 30 minutes after each 50 nm of of gold (i.e. deposit in three 50 nm runs with 30 minute pauses between each run)

### 2.7	PATTERN METAL VIA LIFTOFF
Materials: 	NMP rinse, IPA, Foam swab (optional) 

Equipment: 	Hot plate, Glass dishes designated for liftoff, Sonicating bath, Stereoscope

_Note: all steps (2.7.1 through 2.7.9) are performed one wafer at a time; repeat the following procedure once for each wafer_

1. Soak wafer in 60 °C NMP rinse for 10-20 minutes with periodic mild agitation until metal begins to visibly lift off of wafer
2. Hold the NMP bath (with the wafer inside) above the sonicating bath and intermittently touch the water surface for intermittent sonication until metal appears to fully lift off
3. Once liftoff appears to be complete, move NMP bath back to the hot plate and move the wafer to a room temperature NMP bath for >5 minutes
   * Do not allow wafer to dry, as this will cause lifted-off metal to permanently stick to the wafer surface
4. Lift wafer out of the room temperature NMP bath, rinse with NMP in a squeeze bottle, and move to an IPA bath for >5 minutes
   * Do not allow wafer to dry, as this will cause lifted-off metal to permanently stick to the wafer surface
5. Inspect the wafer for any remaining metal while submerged in IPA under a stereoscope
   * If any undesired metal remains (metal that has not yet been lifted off or metal flakes sitting on the surface), move wafer back to the warm NMP bath and repeat process from step 2.7.2
   * If any stubborn metal remains after repeating sonication, a foam swab can be used to gently dislodge metal from the wafer surface
6. Lift wafer out of the IPA bath, rinse with IPA in a squeeze bottle, and move to a DI water bath for >3 minutes
   * Do not allow wafer to dry, as this will cause lifted-off metal to permanently stick to the wafer surface
7. Re-inspect the wafer for any remaining metal while submerged in water under the stereoscope
   * If any undesired metal remains (metal that has not yet been lifted off or metal flakes sitting on the surface), move wafer back to the warm NMP bath and repeat process from step 2.7.2
8. Rinse wafer with DI water 3 times, and blow dry with N2
9. Inspect metal features under microscope and return to step 2.7.2 if any metal or photoresist remains

## 3 Deposit Top Parylene C
### 3.1	DESCUM WAFER
Equipment: 	RIE or Asher

1. Descum (clean) wafers in the RIE or Asher using the following recipe:
   * 100 mT, 100 W, 50 sccm O2, 60 seconds

### 3.2	SILANIZATION
_Note: this step should be performed within 12 hours of Parylene deposition (step 3.3)_

Materials: 	A-174 Silane

Equipment: 	Glass dishes designated for A-174, Aluminum foil

1. Prepare a mixture of 900 mL DI water, 900 mL isopropanol, and 9 mL A-174 silane in a large glass beaker
   * This volume is used for batches of 12 wafers; smaller quantities using the same ratio can be used for smaller batches
2. Cover the beaker with aluminum foil and let sit for at least 2.5 hours, but no more than 24 hours
3. Transfer the A-174 mixture into a crystalizing dish
4. Soak wafers face up in the A-174 mixture for 30 minutes
5. Remove the wafers and place on tex-wipes in the fume hood face up and air dry for 30 minutes
6. Rinse the wafers thoroughly with IPA for 30 minutes
7. Blow dry with N2

### 3.3	DEPOSIT PARYLENE C
_Note: this step should be performed within 12 hours after silanization (3.2)_

Materials: 	Parylene dimer

Equipment: 	Parylene PVD

1. Label backside of each wafer using a permanent marker with the wafer number, date, and which shelf it will be loaded on
2. Deposit 6-7 µm of Parylene C on the desired number of wafers
   * 16-18 g of dimer is typical for a batch of 12 wafers, but amount should be verified by comparing to past Parylene runs and adjusted as needed
   * 12 wafers per batch is recommended

## 4 Pattern Parylene (Step 1 - Top Open Features and Edges)
### 4.1	DRYBAKE
_Note: this step should be performed immediately before photoresist deposition (step 4.2)_

Equipment: 	Vacuum oven with N¬2

1. Bake wafers at 60 °C in an oven under light vacuum (35-40 cmHg) and N¬2 flow (15-20 sccm) for >15 minutes

### 4.2	DEPOSIT PHOTORESIST
_Note: this step should be performed immediately after drybake (step 4.1)_

Materials: 	P4620 photoresist, Edge bead removal solvent

Equipment: 	Spin coater, Hot plate

1. Degas photoresist for >1 hour prior to spinning (open bottle and set it in the hood with the lights off) 
2. Coat 2 dummy wafers in spin coater prior to coating real wafers

_Note: this step saturates the machine with photoresist and changes the atmosphere in the spinner, leading to more consistent photoresist thicknesses between wafers_

_Note: the remaining steps (4.2.3 through 4.2.8) are performed one wafer at a time; repeat the following procedure once for each wafer_

3. Blow wafer with N¬2 to remove any particles on the surface 
4. Spin photoresist to 9-12 µm thickness using the following recipe:
   * 5 s, 500 RPM, accl 4 (spreads out PR puddle)
   * 45 s, 2000 RPM, accl 15 (defines desired thickness)
   * 2 s, 4500 RPM, accl 15 (edge bead removal)

_Note: If photoresist is not within the range of 9-12 µm, the speed must be re-calibrated; photoresist thickness can be measured after development (step 4.4) is complete_

5. Remove outer ~5 mm of photoresist using a swab and edge bead removal solvent
   * This can either be done manually or by spinning the wafer in the spinner at low speed (~750 RPM) and touching the edge with a solvent-saturated swab
6. Soft bake at 90 °C for 5 minutes
7. Let wafer sit at room temperature for >3 minutes (rehydration)
8. If photoresist is not applied correctly (e.g. if not enough photoresist is used to cover the entire wafer or a particle is stuck on the surface), remove the photoresist using the procedure in appendix C and return to step 4.1

### 4.3	EXPOSE PHOTORESIST
Equipment: 	Mask aligner, Etch mask 1, Plastic tray

1. Load metal mask into the mask aligner

_Note: all steps (4.3.2 through 4.3.4) are performed one wafer at a time; repeat the following procedure once for each wafer_

2. Load wafer into the mask aligner and align the metal layer to the the mask pattern
3. Expose wafer through etch mask 1 in soft contact mode at 420 mJ/cm2 
   * 15 mW/cm2 x 28 s recommended
   * Other lamp settings and timing can be used as long as the exposure dose remains the same (e.g. 12 mW/cm2 x 35 s = 420 mJ/cm2)
4. Place wafer immediately into DI water bath after exposure for at least 2 minutes to prevent overheating

### 4.4	DEVELOP PHOTORESIST
Materials: 	340 developer

Equipment: 	Plastic trays: general use (unlabeled) and designated for developer

_Note: all steps (4.4.1 through 4.4.5) are performed one wafer at a time; repeat the following procedure once for each wafer_

1. Develop wafer in developer bath (1:4 ratio of 340 developer to DI water) for 75 seconds with mild agitation
   * Development time will need to be adjusted based on age of photoresist and developer and environmental conditions 
2. After development, move wafer quickly to a water bath, then flush 3x with DI water
3. Blow dry with N2
4. Inspect developed features under microscope and develop for additional time if needed
5. If photoresist is not applied correctly (e.g. if the exposure dose is not correct, if it has been overdeveloped, or it has been scratched), remove the photoresist using the procedure in appendix C and return to step 4.1

### 4.5	ETCH PARYLENE
1. Etch through the thickness of the top Parylene layer (down to the metal layer for any exposed metal features) on each wafer using the DRIE (procedure in appendix A)

### 4.6	REMOVE REMAINING PHOTORESIST
1. Strip remaining photoresist off each wafer per the procedure in appendix C

## 5 Pattern Top Parylene (Step 2 - Edges Only)
1. Repeat step 4 using etch mask 2 and etching through any remaining Parylene (thickness of the base Parylene)

## 6 Release Devices
Equipment: 	Scalpel, Sharp tweezers, Microscope

1. To remove a single device:
   * Place a droplet of water at the device edge (near one of the handling tabs)
   * Looking through a microscope, use a scalpel to gently lift the edge of the device, allowing the water to wick between the Parylene and the wafer
   * Peel the device off the wafer using sharp tweezers, holding on to the handling tab only, allowing water to continue wicking underneath the device as its lifted off
   * Add more water as needed
2. To remove all devices on a wafer:
   * Submerge the wafer in water
   * Devices should begin to lift off on their own, or you can peel the devices off individually while submerged using sharp tweezers or a scalpel

# Appendices
## Parylene Etching Procedure (DRIE)
Equipment: 	DRIE

1. Etch wafers in the DRIE through the patterned photoresist using the procedure developed in Meng et al, 2008 [2]
2. After each step, inspect wafers for any remaining Parylene in the etched areas and continue etching as needed
3. If no photoresist remains, stop etching, remove photoresist via the procedure in appendix C, and re-pattern a new photoresist layer for the current mask pattern, starting from the drybake step

## Parylene Etching Procedure (RIE)
Equipment: 	RIE

1. Etch wafers in the RIE through the patterned photoresist using the following parameters:
   * 150 mT, 150 W, 50 sccm O¬2
   * Multiple wafers can be etched at one time (if the chamber is large enough)
   * Perform in two or more steps of 15 minutes or less, rotating the wafer(s) 90-180 degrees with each step
2. After each step, inspect wafers for any remaining Parylene in the etched areas and continue etching as needed
   * Etch rate varies depending on equipment used and number of wafers loaded in the machine, but should be on the order of 0.15-0.20 µm/minute
3. If no photoresist remains, stop etching, remove photoresist via the procedure in appendix C, and re-pattern a new photoresist layer for the current mask pattern, starting from the drybake step

## Photoresist Stripping Procedure
Materials: 	Acetone, IPA

Equipment: 	Plastic trays

1. Soak wafer in an acetone bath for 30-60 seconds with mild agitation to remove the majority of photoresist
2. Move wafer to a second acetone bath and soak for >3 minutes with periodic mild agitation
3. Move wafer to an IPA bath and soak for >3 minutes with periodic mild agitation
4. Move mask to a water bath and soak for >1 minutes with periodic mild agitation
   * Watch out for devices lifting off of the wafer at this stage, and skip the next step if it will result in loss of devices 
5. Rinse gently with water, blow dry with N2

## Material Sources
_Note: Standard materials (e.g. acetone, DI water, cleanroom wipes, etc.) are not listed_

Material | Supplier
-- | --
CR-7 chrome   etchant | Transene,   Danvers, MA
Parylene   dimer | Specialty   Coating Systems, Indianapolis, IN
P4620   photoresist | AZ Electronic   Materials, Branchburg, NJ
5214   photoresist | AZ Electronic   Materials, Branchburg, NJ
340 developer | AZ Electronic   Materials, Branchburg, NJ
Edge Bead   Removal (EBR) solvent | AZ Electronic   Materials, Branchburg, NJ
NMP Rinse | AZ Electronic   Materials, Branchburg, NJ
Titanium | Provided by   USC cleanroom
Platinum | Provided by   USC cleanroom
Gold | Provided by   USC cleanroom
Nanostrip 2X | CMC   Materials, Santa Ana, CA

## Equipment Models
_Note: Standard equipment (e.g. tweezers, microscopes, N2 gun, scale, etc.) are not listed_

Equipment | Model # | Supplier
-- | -- | --
Vacuum oven with N2 (1) | TVO-2 | Cascade Tek   Inc., Longmont, CO
Vacuum oven with N2 (2) | VO914A | Lindberg/Blue   M, New Columbia, PA
Profilometer | DektakXT | Bruker,   Billerica, MA
Spin coater | WS-400B-6NPP   Lite | Laurell Technologies,   North Wales, PA
Hot plate (1) | PMC 730   Dataplate | Barnstead/Thermolyne,   Dubuque, IA
Hot plate (2)  | 1000-1 | Electronic   Micro Systems, Sutton Coldfield, UK
Sonicating bath | 3510 | Branson   Ultrasonics, Danbury, CT
DRIE | Plasmalab 100 | Oxford   Instruments, Bristol, UK
RIE (1) | PlasmaPro 80 | Oxford   Instruments, Bristol, UK
RIE (2) | Series 85 | Technics,   Pleasanton, CA
Asher | CV200RFS | Yield   Engineering Systems, Fremont, CA
Mask aligner | Model 200 | OAI, San   Jose, CA
E-beam evaporator (1) | Mark 40 | CHA   Industries, Livermore, CA
E-beam evaporator (2) | PRO Line PVD   75 | Kurt J. Lesker,   Jefferson Hills, PA
Parylene PVD | PDS 2010   Labcoter | Specialty   Coating Systems, Indianapolis, IN

## References
1.	B. Thielen and E. Meng, “Characterization of thin film Parylene C device curvature and the formation of helices via thermoforming,” J. Micromechanics Microengineering, in review.
2.	E. Meng, P. Y. Li, and Y.-C. Tai, “Plasma removal of Parylene C,” J. Micromechanics Microengineering, vol. 18, no. 4, p. 045004, 2008, doi: 10.1088/0960-1317/18/4/045004.
