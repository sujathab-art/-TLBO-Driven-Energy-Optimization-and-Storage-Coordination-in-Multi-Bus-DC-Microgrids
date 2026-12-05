**Title** -  A Model-Independent TLBO-Based Energy Management Strategy for Voltage Regulation and Hybrid Storage Coordination in Multi-Bus DC Microgrids

## Authors and Affiliations

**Sujatha Banka**, Research scholar, Electrical and Electronics Engineering Department at JNTUA Ananthapuramu, A.P, India and Associate Professor in Electrical and Electronics Engineering Department at BVRIT HYDERABAD college of Engineering for Women, Hyderabad, Telangana, India

**D. V. Ashok Kumar**, Professor, Department of Electrical and Electronics Engineering, RGM College of Engineering and Technology, Nandyala, Andhra Pradesh, India.

## Abstract
Effective energy management in DC microgrids (DCMGs) requires bus-voltage regulation, load sharing and coordinated operation of battery and supercapacitor (SC) storage under intermittent photovoltaic (PV) generation and varying load demand. Model-based controllers depend on accurate network parameters, data-driven controllers require extensive training, and most metaheuristic energy management systems (EMSs) operate at scheduling time scales. This paper proposes a measurement-driven EMS based on teaching–learning-based optimization (TLBO), which has no algorithm-specific control parameters. The EMS minimizes a unified cost combining bus-voltage deviation, power-balance error, state-of-charge (SoC) imbalance and SC over-utilization. It executes one teacher phase and one learner phase per sampling instant on a warm-started population, requiring a fixed 30 cost evaluations per step, and converts the resulting power setpoints into current references for the local converters. In MATLAB/Simulink simulations of a four-bus, 48 V ring DCMG, the maximum bus-voltage deviation remained below 1.3\%. Compared with conventional droop control, the maximum voltage deviation was reduced by 66\%, SoC imbalance by 80\%, and recovery time was reduced from 218 ms to 85 ms. Experiments on a three-node, 36 V laboratory DCMG with a physical battery, a bidirectional converter and MODBUS-based supervisory control kept all bus voltages within 1.5% of the reference.

## Research Objectives

Develop a TLBO-based EMS for a multi-bus DC microgrid.

Coordinate battery and supercapacitor power sharing.

Minimize DC-bus voltage deviation and power-balance error.

Improve storage SoC coordination.

Reduce excessive supercapacitor utilization.

Evaluate the EMS under photovoltaic intermittency and load variations.

Develop a computationally strategy suitable for real-time-oriented implementation.

## Optimization Objectives

The TLBO optimization considers:

DC-bus voltage deviation

Power-balance error

Battery/supercapacitor SoC disparity

Supercapacitor over-utilization

Coordinated battery–supercapacitor power allocation

The exact mathematical formulation and parameter values should be taken from the corresponding manuscript and simulation files included in this repository.

## Software  Requirements
MATLAB 2023b or later

The exact MATLAB release and toolbox requirements should be checked in the individual scripts and model files.

## MATLAB_Code
Contains MATLAB script/function  used for implementation and analysis of the proposed TLBO-based EMS.

## How to Run the Simulation

1. First, run the Plant Model to initialize and execute the complete microgrid system.
2. After the Plant Model is running, open the Control Block named “Co-operative Control.”
3. Inside the Co-operative Control block, locate the MATLAB Function block.
4. Run the MATLAB Function to execute the proposed control algorithm.
5. Observe the corresponding simulation results and waveforms.

   
## Google drive link for Video Presentation

https://drive.google.com/file/d/1rbzazbjZu-uPzMpMHvzSxihVqDqUIz3a/view?usp=drive_link


# For more info, Contact:
sujatha.b@bvrithyderabad.edu.in,sujathareddy4311@gmail.com
