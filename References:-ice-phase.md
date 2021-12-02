### terminology, basics:
- Vali 1985 ([BAMS](https://www.jstor.org/stable/26224596), J. Rech. Atmos., [J. Aerosol Sci.](https://doi.org/10.1016/0021-8502(85)90009-6))    
  "_Nucleation terminology_"
- [Vali et al. 2015](https://doi.org/10.5194/acp-15-10263-2015)    
  "_Technical Note: A proposal for ice nucleation terminology_"
- [Kokhanovsky 2021](https://doi.org/10.1007/978-3-030-86589-4_1)   
  "_Microphysics and Geometry of Snowpack_"

### books:
- [Andronache (ed.) 2018 (Springer)](https://doi.org/10.1016/C2016-0-00556-9)    
  "Mixed-Phase Clouds: Observations and Modeling"

### aerosol size/composition/mixing state vs. IN:
- [Riemer et al. 2019](https://doi.org/10.1029/2018RG000615)   
  "Aerosol Mixing State: Measurements, Modeling, and Impacts"
  > 6.3.2 Mixing State Impacts on Ice Nucleating Particles (INPs)

### stochasticity:
- [Vali & Stansbury 1966 (Can. J. Phys.)](https://doi.org/10.1139/p66-044)    
  "_Time-dependant characteristics of the heterogeneous nucleation of ice_"
- [Vali 1994](https://doi.org/10.1175/1520-0469(1994)051%3C1843:FRDTHN%3E2.0.CO;2)    
  "_Freezing rate due to heterogeneous nucleation_"
- [Koop et al. 1997 (J. Phys. Chem. A 101)](https://doi.org/10.1021/jp9626531)   
  "_Freezing of HNO3/H2SO4/H2O Solutions at Stratospheric Temperatures:  Nucleation Statistics and Experiments_"
- [Vali 2008 (Atmos. Chem. Phys.)](https://doi.org/10.5194/acp-8-5017-2008)   
  "_Repeatability and randomness in heterogeneous freezing nucleation_"
- [Vali 2014 (Atmos. Chem. Phys.)](http://dx.doi.org/10.5194/acp-14-5271-2014)    
  "_Interpretation of freezing nucleation experiments: singular and stochastic; sites and surface_"

### Monte-Carlo simulation of immersion freezing:
- [Vali 1971](https://doi.org/10.1175/1520-0469(1971)028%3C0402:QEOERA%3E2.0.CO;2)    
  "_Quantitative Evaluation of Experimental Results an the Heterogeneous Freezing Nucleation of Supercooled Liquids_"
  > Consecutive sets of numbers were assigned to each successive temperature interval in proportion to the assumed concentrations for the intervals. Random numbers generated in the computer were then compared to the assigned numbers and the temperatures to which those numbers belonged were taken as the freezing temperatures of drops.
- [Alpert & Knopf 2016](https://doi.org/10.5194/acp-16-2083-2016)   
  "Analysis of isothermal and cooling-rate-dependent immersionfreezing by a unifying stochastic ice nucleation model"
  > For IFSs (immersion  freezing  simulations) in which a cooling rate, r, is applied, J_het as a function of T and aqueous solution water activity, aw, can be calculated following the water activity-based  immersion  freezing  model  (ABIFM)  applicable  for both pure water (aw=1.0) and aqueous solution (aw<1.0) droplets.  These  IFSs  generate  frozen  and  unfrozen  droplet fraction data, fufz and ffrz, respectively, and using a Monte Carlo  method  in  which  10^5 IFSs  are  performed  under  the same conditions, 5th and 95th percentile bounds are derived as uncertainty estimates
- [Kubota 2019 (Cryst. Eng. Comm.)](https://doi.org/10.1039/C9CE00246D)   
  "Random distribution active site model for ice nucleation in water droplets"
  > Monte Carlo simulations are performed to generate both the nucleation time distributions and the nucleation temperature distributions
- [Shima et al. 2020 (Geosci. Model Dev.)](https://doi.org/10.5194/gmd-13-4107-2020)   
  "_Predicting the morphology of ice particles in deep convection using the super-droplet method: development and evaluation of SCALE-SDM 0.2.5-2.2.0, -2.2.1, and -2.2.2_"
  > The freezing temperature Tfz corresponds to the highest temperature at which the first INAS appears on the insoluble substance's surface. Let A_insol be the insoluble substance's surface area. Then, the probability that Tfz is larger than T can be calculated as P(T_fz > T)=1−exp[−A_insol n_S(T)]... We can determine Tfz by selecting a random number that follows this probability distribution.

### kinematic 1D/2D prescribed-flow model studies with ice phase:
- KiD 1D:
  - [Field et al. 2012 (J. Atmos. Sci. 69)](https://doi.org/10.1175/JAS-D-11-026.1)   
    "_Ice in Clouds Experiment–Layer Clouds. Part II: Testing Characteristics of Heterogeneous Ice Formation in Lee Wave Clouds_"
  - [Gettelman & Morrison 2015 (J. Climate 28)](https://doi.org/10.1175/JCLI-D-14-00102.1)    
    "_Advanced Two-Moment Bulk Microphysics for Global Models. Part I: Off-Line Tests and Comparison with Other Schemes_"
- other 2D:
  - [Gedzelman & Arnold 1994 (J. Geophys. Res. 99)](https://doi.org/10.1029%2F93JD03518)    
   "_Modeling the isotopic composition of precipitation_"

### parameterisations of immersion freezing:
- as a function of water activity (ABIFM):
  - [Knopf & Alpert 2013 (Farad. Discuss.)](https://doi.org/10.1039/C3FD00035D)    
    "_A water activity based model of heterogeneous ice nucleation kinetics for freezing of water and aqueous solution droplets_"
- as a function of temperature (INAS / singular hypothesis / deterministic approach):
  - [Connolly et al. 2009](https://doi.org/10.5194/acp-9-2805-2009)    
    "_Studies of heterogeneous freezing by three different desert dust samples_" 
  - [DeMott et al. 2010](https://doi.org/10.1073/pnas.0910818107)     
    "_Predicting global atmospheric ice nuclei distributions and their impacts on climate_"
  - [Niemand et al. 2012](https://doi.org/10.1175/JAS-D-11-0249.1)    
    "_A particle-surface-area-based parameterization of immersion freezing on desert dust particles_"
  - [DeMott et al 2015 (Atmos. Chem. Phys.)](https://doi.org/10.5194/acp-15-393-2015)    
    "_Integrating laboratory and field data to quantify the immersion freezing ice nucleation activity of mineral dust particles_" 

### sedimentation & collisions:
- [Jucha et al. 2018](https://doi.org/10.1103/PhysRevFluids.3.014604)    
  "_Settling and collision between small ice crystals in turbulent flows_"
- [Naso et al. 2018 (J. Fluid Mech.)](https://doi.org/10.1017/jfm.2018.238)    
  "_Collision rate of ice crystals with water droplets in turbulent flows_"
- [Sheikh et al. 2020 (J. Fluid Mech.)](https://doi.org/10.1017/jfm.2019.1041)    
  "Importance of fluid inertia for the orientation of spheroids settling in turbulent flow"

### bacteria:
- [Vali et al. 1976](https://doi.org/10.1175/1520-0469(1976)033%3C1565:BINPIB%3E2.0.CO;2)    
  "_Biogenic Ice Nuclei. Part II: Bacterial Sources_"

### measurement-LES corroboration:
- [Fridlind et al. 2012](https://doi.org/10.1175/JAS-D-11-052.1)   
  "_A FIRE-ACE/SHEBA Case Study of Mixed-Phase Arctic Boundary Layer Clouds: Entrainment Rate Limitations on Rapid Primary Ice Nucleation Processes_"
- [Savre & Ekman 2015](https://doi.org/10.1002/2014JD023006)   
  "_Large-eddy simulation of three mixed-phase cloud events during ISDAC: Conditions for persistent heterogeneous ice formation_"

### particle-based modelling:
- [Jensen & Pfister 2004 (J. Geophys. Res. 109)](http://doi.org/10.1029/2003JD004022)   
  "_Transport and freeze‐drying in the tropical tropopause layer_"
- [Paoli et al. 2004 (J. Fluid Mech. 502)](https://doi.org/10.1017/S0022112003007808)   
  "_Contrail formation in aircraft wakes_"
- [Shirgaonkar & Lele 2006](https://doi.org/10.2514/6.2006-1414)   
  "_Large Eddy Simulation of Early Stage Contrails: Effect of Atmospheric Properties_"
- [Sölch & Kärcher 2010](https://doi.org/10.1002/qj.689)    
  "_A large-eddy model for cirrus clouds with explicit aerosol and ice microphysics and Lagrangian ice particle tracking_"
- [Sölch & Kärcher 2011](https://doi.org/10.1002/qj.764)    
  "_Process-oriented large-eddy simulations of a midlatitude cirrus cloud system based on observations_"
- [Unterstrasser & Sölch 2014](http://doi.org/10.5194/gmd-7-695-2014)    
  "_Optimisation of the simulation particle number in a Lagrangian ice microphysical model_"
- [Unterstrasser 2014](https://doi.org/10.1002/2013JD021418)    
  "_Large-eddy simulation study of contrail microphysics and geometry during the vortex phase and consequences on contrail-to-cirrus transition_"
- [Unterstrasser 2016 (Atmos. Chem. Phys.)](http://doi.org/10.5194/acp-16-2059-2016)    
  "_Properties of young contrails – a parametrisation based on large-eddy simulations_"
- [Brdar & Seifert 2018](https://doi.org/10.1002/2017MS001167)    
  "_McSnow: A Monte‐Carlo Particle Model for Riming and Aggregation of Ice Particles in a Multidimensional Microphysical Phase Space_"
- [Shima et al. 2020 (Geosci. Model Dev.)](https://doi.org/10.5194/gmd-13-4107-2020)   
  "_Predicting the morphology of ice particles in deep convection using the super-droplet method: development and evaluation of SCALE-SDM 0.2.5-2.2.0, -2.2.1, and -2.2.2_"
