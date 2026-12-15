---
title: SDM meets Isotopes

description: |
  We develop a novel particle-based Monte-Carlo cloud and precipitation 
    microphysics model resolving the dynamics of water isotopic composition 
    upon kinetically limited diffusional processes and particle collisions.

people:
  - agnieszka_zaba
  - sylwester_arabas

image: "/img/isotopes.jpg"
layout: project
---

### Modelling isotopic signatures in precipitation using particle-based cloud microphysics
We model the evolution of isotopic composition of water droplets and ambient vapour.
Our focus is on stable water isotopologues: H<sub>2</sub>O, <a href="https://en.wikipedia.org/wiki/Semiheavy_water">HDO</a>, 
  <a href="https://en.wikipedia.org/wiki/Heavy_water#Heavy-oxygen_water">H<sub>2</sub><sup>18</sup>O, H<sub>2</sub><sup>17</sup>O</a>.
Among considered processes are the diffusional and collisional growth/breakage 
  of droplets and the concurrent <a href="https://en.wikipedia.org/wiki/Kinetic_fractionation">isotopic kinetic fractionation</a>.

We use the Lagrangian particle-based approach for modelling cloud microphysics.
Particle-resolved formulation, using the so-called super-droplet Monte-Carlo method, 
  offers a uniquely suitable framework 
  for simulating the isotopic fractionation in clouds and precipitation.
This is due to the ability to represent, with high fidelity, the dynamics of particles in
  a multidimensional space of attributes.

Among the attributes of super-particles are such extensive quantities 
  as mass of water per droplet,
  and the multiplicity, i.e. the number of real-world particles 
  represented by a computational super-particle.
In this project, the set of attributes is extended to include: moles of deuterium
(D), oxygen-17 (<sup>17</sup>O), and oxygen-18 (<sup>18</sup>O).
The evolution in time of a droplet water isotopic composition is driven by
  kinetically limited diffusion processes (condensation, evaporation, 
  deposition, sublimation), and is further modulated by collision-triggered <a href="https://en.wikipedia.org/wiki/Coalescence_(physics)">coalescence</a> and breakage.
Isotopic composition in the vapour changes due to advection and diffusional growth.
It is represented by molality in dry air, which is the number of the moles
  of a given heavy isotope over the mass of dry air.
This parameter is chosen to be consistent with the advection logic of dynamical cores
  advecting mixing ratios (i.e. with the dry-air flow assumed to act as a carrier flow for trace constituents).

Defining and prototyping a new model of the above phenomena, 
  we use [PySDM](https://open-atmos-krk.github.io/projects/pysdm.html) -
  a Python particle-based cloud microphysics package developed and maintained in our group.

Our objective is to create a novel tool enabling:
 - usage of isotopic composition data to constrain the unknown aspects of cloud microphysical processes 
   such as evolution of supersaturation, turbulent mixing, and formation of hydrometeors;
 - improvements in methods for inferring atmospheric thermodynamic state from meteoric water 
   isotopic composition data (e.g., from ice cores). 

### Project publications
- <a href="https://ams.confex.com/ams/2026Summit/meetingapp.cgi/Paper/482152">Żaba et al. 2026 (AMS Madison Summit, 17<sup>th</sup> Conference on Cloud Physics, Madison, WI, USA): "<em><cite>Modeling</cite> Isotopic Fractionation with Particle-Based Microphysics Using the <cite>Bolin</cite> Number</em>"</a>

### 🎓 Student project opportunities
- Extending PySDM to explicitly resolve droplet heat budget and thus capture non-equilibrium drop temperature 
  (as an alternative to the current equilibrium approximation). 

### Acknowledgement
This project received support from
<a href="https://ncn.gov.pl/en">Polish National Science Centre</a> (SONATA grant no. <a href="https://projekty.ncn.gov.pl/en/index.php?projekt_id=499886">2020/39/D/ST10/01220</a>, PRELUDIUM grant no. 2026/61/N/ST10/05032) and the
<a href="https://excellence.agh.edu.pl/">Excellence Initiative – Research University programme at the AGH University of Krakow</a> (priority research area: Water-Energy-Climate).

