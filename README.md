## Hi, I'm Vinay 👋

# 💫 About Me:
I'm an aerospace engineer specialising in fluid mechanics, combustion and computational fluid dynamics. I'm interested in how fluids move, mix and burn inside real engineering systems, and in using simulation and experiments together to understand and improve them.<br><br>To do that I build my own analysis tools (MATLAB, Python, Cantera) and run production CFD in OpenFOAM and Ansys CFX, including on the LRZ high-performance computing cluster. Every project below states the problem, the method and what I found.


## 🌐 Socials:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/vinay-parmesh) 

# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![OpenFOAM](https://img.shields.io/badge/OpenFOAM-3F7FBF?style=for-the-badge)
![Ansys CFX](https://img.shields.io/badge/Ansys_CFX-FFB71B?style=for-the-badge&logoColor=black)
![Ansys Fluent](https://img.shields.io/badge/Ansys_Fluent-FFB71B?style=for-the-badge&logoColor=black)
![EON](https://img.shields.io/badge/EON-6A4C93?style=for-the-badge)
![HPC](https://img.shields.io/badge/HPC_LRZ_%26_SLURM-2E7D32?style=for-the-badge)


# 💻 Tech Stack:
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white)
![OpenFOAM](https://img.shields.io/badge/OpenFOAM-3F7FBF?style=for-the-badge)
![Ansys CFX](https://img.shields.io/badge/Ansys_CFX-FFB71B?style=for-the-badge&logoColor=black)
![Ansys Fluent](https://img.shields.io/badge/Ansys_Fluent-FFB71B?style=for-the-badge&logoColor=black)
![EON](https://img.shields.io/badge/EON-6A4C93?style=for-the-badge)
![HPC](https://img.shields.io/badge/HPC_LRZ_%26_SLURM-2E7D32?style=for-the-badge)


# 🎓 Theses:

### ☄️ [Master's thesis: can adaptive kinetic Monte Carlo follow how a re-entry heat shield breaks down?](https://github.com/VinayParameshwar/akmc-thermal-protection-materials)
*TUM, Chair of Thermodynamics · EON, LAMMPS*

Evaluated whether adaptive kinetic Monte Carlo with a reactive force field (EON coupled to LAMMPS with ReaxFF) can follow the chemical breakdown of ablative re-entry heat-shield materials. Distinguished the degradation pathways of a phenolic resin from those of an oxygen-functionalised graphene and located the conditions under which the method stalls.

### 🔥 [Semester thesis: dilution air injection in a hydrogen-fuelled RQL combustor](https://github.com/VinayParameshwar/RQL_Combustor_Dilution_Zone_Design_TUM)
*TUM, Assistant Professorship of Sustainable Future Mobility · MATLAB, Cantera*

Designed two MATLAB tools, coupled to Cantera, that size the dilution air holes of a rich-quench-lean combustor for a target jet penetration and match each design to hardware the TUM test rig already offers. Derived closed-form expressions for how the required hole diameter varies with equivalence ratio and air split.


# 🚀 Projects:

### 💨 [Dilution jet mixing in an RQL combustor: how far can RANS be trusted?](https://github.com/VinayParameshwar/opposed-jet-dilution-cfd)
*OpenFOAM, Python*

Validated a 3D compressible RANS model of dilution jets in a confined crossflow against the NASA CR-168031 test case, closing the mass balance exactly and matching outlet temperature to the energy balance within 0.4 K. Quantified the numerical uncertainty in jet penetration and peak temperature through a mesh-independence study.

### ✈️ [Induced drag of nonplanar wingtips](https://github.com/VinayParameshwar/nonplanar-wingtip-induced-drag)
*Python, OpenVSP, VSPAERO*

Developed lifting-line and vortex-lattice solvers in Python to compare the induced drag of nonplanar wingtip configurations at fixed lift and root bending moment, and verified both against VSPAERO. RESULT_PLACEHOLDER

### ⚙️ [Rotor relief in an axial compressor (35 vs 39 blades)](https://github.com/VinayParameshwar/Turbomachinery_Rotor_Relief_CFD)
*Ansys CFX, with Prithvi Naga Simha*

Quantified how raising an axial compressor rotor from 35 to 39 blades alters stage performance, combining a meanline design calculation, a 2D cascade check and a 3D single-passage model mapped from surge to choke. Established that the added blades reduce blade loading and separation at surge and raise the pressure ratio there, at the cost of higher loss per blade and earlier choking.

### 🧪 [Methane combustion modelling and mechanism reduction](https://github.com/VinayParameshwar/methane_combustion_chemistry)
*Cantera, PyMARS, RMG*

Reduced GRI-Mech 3.0 from 325 to 58 reactions with PyMARS while preserving ignition delay from 700 to 1350 K. Validated flame speed and ignition delay against experimental data and traced the flame-speed error of an RMG-generated mechanism to missing HO₂ and formyl chemistry.

### 🌬️ [Wind turbine wake and performance](https://github.com/VinayParameshwar/wind_turbine_experimental_analysis)
*MATLAB*

Characterised how blade pitch reshapes the wake of a scaled wind turbine, calibrating the sensors and traversing a fast-response five-hole probe three rotor diameters downstream. Linked the deepest velocity deficit and strongest turbulence to the pitch that extracted the most energy, and recovered Kolmogorov's −5/3 law in the measured spectra.

