# SORA

SORA is an abbreviation for "Specific Operations Risk Assessment". It proposes a
methodology for the risk assessment primarily required to support the application for an
authorization to operate a Unmanned Aircraft System (UAS) within the specific a category.

## Holistic Risk Model (HRM)
The risk model used for SORA is based on these terms. It is a framework that is based on identifying the elements described below.

**Risk:** The combination of the frequency (probability) of an occurrence and its associated level of severity.

**Harm identification:** Identification of the Harms the drone can do on persons/structures. Ex. Fatal Injury, minor damages, etc.

**Hazard identification:** Identification of the hazards operation can undergo. UAS out of control is the main example used.

**Identification of generic threats:** Identification of threats that can cause the above Hazards. Ex. could be loss of link, aircraft on collision course, human errors etc.

**Harm Barrier Identification:** Identification of barriers that can, when a hazard/incident happen, decrease the likelihood of harm.

**Threat Barrier Identification:** Identification of barriers that can mitigate a threat for a defined harzard, by decreasing the chance of the hazard ever happening. 

## Risk Analysis
The risk of fatal injuries to people on the ground or in the air, along with the likelihood of damage to critical infrastructure can be calculated by multiplying: The chance of having UAS out of control, times likelihood of person/other UAV/critical infrastructure struck, times likelihood that person is killed/uav cannot continue safely/the critical infrastructure is damaged when struck. 
These three things can be evaluated individually. Uncertainties can be difficult to figure out. 

The number of fatal injuries to third parties on ground, is chosen as the best parameter to reflect risk, when looking across categories (open, specific, certified).

## Steps of SORA (8 in total)
There exists 8 steps that an applicant needs to go through.

**0. Initial Evaluation**  
Verify that the operation is feasible, and that no specific exclusions from local authorities are present, and that it is subject to a standard scenario. 

**1. ConOps Description**  
collect and provide sufficient technical, operational and human information related to the operation. It's the foundation for the rest of the SORA process and risk assessment.

**2A. Determination of the initial UAS Ground Risk Class (GRC)**  
Determine how risky it is to fly in relation to people on the ground. Small drones over non populated areas are the best, large drones over urban areas the worst.

**2B. Determination of the intrinsic UAS Air Risk Class (ARC)**  
Same as above, but with other UAVs in the air. Depends on the air traffic density.

**3A. Harm Barriers and GRC adaptation**  
How harm barriers can decrease Ground Risk. Like, does the drone have a parachute to reduce ground impact or geofencing to ensure it's within bounds. Positive numbers represent increased risk, negative reduced.

**3B. Harm Barriers and ARC adaptation**  
Similar to above, but with Air Risk. Examples could be collision avoidance.

**4. Lethality Determination**  How lethal is the drone if it crashes into people. Three categories, High, Average and Low. Depends on the drone setup, it's material, what blades/rotors it has, etc.

**5. Specific Assurance and integrity levels (SAIL)**  
A level determined based on the GRC, ARC and lethality parameter. The levels goes from 0 to 6, and will indicate if there are further activities required to ensure the operation is commensurate with the proposed ConOps.

**6. Identification of recommended threat barriers**  
A long list of recommendations of different threat barriers (stuff we can do to avoid the UAS goes out of control). Based on the SAIL, the different barriers are labeled with the following: O is Optional, L is recommended with Low robustness, M is recommended with Medium robustness, H is recommended with
High robustness. 

**7. Feasibility Check **  
With all the above determined, we can now make a feasibility check, to ensure we can achieve the ConOps described. Here it is also time for determining changes to the operation, to maybe lower the SAIL. Example, one might try to move the operation from a populated area, to a sparsely populated area to lower the SAIL and get the whole thing accepted. Or one might implement a parachute or other technicalities to ensure we meet the recommended barriers. 

**8. Verification of robustness and effectiveness of proposed barriers**  
To ensure that things work as we say they do, we have to verify both robustness and effectiveness of the proposed barriers. This means that example parachutes should be tested, documented and verified, or that the operator has the required education on paper. 

