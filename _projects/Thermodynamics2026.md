---
layout: project
title: Automobile Air Conditioning System 
description: ENDRD 2210 Final Project 
technologies:

featured: false   # change to true to always show this project on your home page
image: /assets/images/IMG_0327.png
imagealt: Illustration of a boxy, faceted spacecraft with glowing blue thrusters and portholes, drifting past two moons
---

For this project, I was tasked with creating an air-conditioning system for a car that uses R-1234yf refrigerant instead of R-134a refrigerant. A complete R-134a baseline cycle is specified. 

The baseline R-134a refrigerant with known states is filled in below:

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1108.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 

For this project, we have the design requirements listed below:

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/PNG image.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 

To begin, we determine the R-1234yf operating pressures. To find these values we used the R-1234yf saturated-temperature table.

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1104.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 


Then, we determined the 4 thermodynamic states. To do this, we found the enthalpy (h) at each state. Finding the h at each state 


<div style="text-align: center;">
  <img src="/Portfolio/assets/images/11.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 


Then, we calculated the R-1234yf system performance. To do this, we must find the refrigeration effect, required refrigerant mass flow rate, Compressor power, Cooling COP, Condenser heat-rejection rate, and compressor inlet volumetric flow rate. 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_3392.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 


Finally, we will compare the R-1234yf results with the R-134a baseline. First, let's take a look at the difference in performance quantities. 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_5139.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 


We will now compare these same values in terms of percentage increase/decrease.

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/therm port.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/d2.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 

Even though the cooling capacity remains the same, R-1234yf requires a 33.17% increase in refrigerant mass flow rate. The compressor displacement must increase by approximately 14.5% to accommodate the increased volumetric flow rate, assuming constant compressor speed and volumetric efficiency. Additionally, the compressor requires approximately 10.6% more power.

The expansion valve may also need to be resized because of the increased mass flow rate, different refrigerant properties, and change in operating pressures. The redesigned system has a lower cooling COP and requires slightly greater heat rejection at the condenser.

So overall, the new compressor must have a displacement of 14.5% greater than the previous compressor. 

In conclusion, here is the final state table for R-1234yf:

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/table.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div>  

And finally, the R-1234yf cycle diagram:
<div style="text-align: center;">
  <img src="/Portfolio/assets/images/r1234dia.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div> 
