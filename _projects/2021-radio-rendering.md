---
layout: project
title: Bridge Truss Design
description: ENGRD 2020 Final Project 
technologies:
  - Excel
featured: false   # change to true to always show this project on your home page
image: /assets/images/IMG_1089.jpeg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---

For Statics, we were asked to create a truss bridge that is meant to hold a 30KN distributed load, to replicate that of a pedestrian bridge. We were given design parameters connected to the width, height, and length of the bridge. Our goal is to design a bridge that supports pedestrians, with a FOS=2, while also taking the self-weight of the bridge into consideration. In order to make sure the bridge is safe, we will check FOS, maximum deflection, and buckling for the compressed members. 

First. I designed the bridge. The given parameters were 12m long and 2-3 m tall. When designing my truss, I decided to use triangles because they are known to be the strongest shape for bridges. See design below:

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1089.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div>

<div style="display: flex; align-items: center; gap: 20px;">
  <img src="/Portfolio/assets/images/IMG_3337.png"
       style="width: 40%; height: auto; object-fit: contain;">
  <div style="flex: 1; text-align: left;">
   Second. We will start by finding the total deflection of the beam. The total deflection must be less than 25 mm. To determine total deflection, we will use the unit load method. The formula is below. N= member force due to actual loading, n= member force due to unit loading, L= member length, A= area, E = Young's modulus. 
  </div>
</div>

Third. We will start by finding N, the member force due to actual loading. We find the reaction forces on the truss and the forces in each 2 force members in the design. We will use the method of joints to do so. Because the bridge design is symmetrical, we only need to solve for half the forces, and then we can reflect over the y-axis. Notice that the truss is supported by a pin and a roller. 

<div style="display: flex; gap: 15px; align-items: center;">
  <img src="/Portfolio/assets/images/IMG_1090.jpeg"
       style="width: 48%; height: auto; object-fit: contain;">
  <img src="/Portfolio/assets/images/IMG_1091.jpeg"
       style="width: 48%; height: auto; object-fit: contain;">
</div>
Now that we have an updated FBD with the reaction forces we can do method of joints.

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1093.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div>

Fourth. We now have N. Now we have to find n, the member force due to unit loading. To do this, we will replace the distributed load with a unit load of 1KN in the middle of the truss. Then we will solve for reaction forces and member forces using the same method as above. 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1095.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div>

Fifth. Now I organized our calculated values into a spreadsheet. Within the spreadsheet, I have functions to calculate the deflection, the maximum strength, and the buckling for each member. [View Bridge Design Spreadsheet](https://docs.google.com/spreadsheets/d/1zH5QRoXqnLdZsCsNXYKNfW9ff8MQLMudTIJQsVu2UPc/edit?usp=sharing)

I decided to use steel as my material for this bridge because steel has great strength considering its low weight. E= 200 GPA and yield strength = 250 MPa. Now we know L, n, N, and E. We need to find A. In order to find A we need to consider all the factors of failure. 

Factor 1: Deflection. The total deflection must be less than 25mm

Factor 2: Factor of Safety. Each beam has a factor of safety of 2, and with a yield strength of 250 MPa, the stress in each beam must not exceed 125 MPa. 

Factor 3: Buckling. Every beam must resist buckling. 

The equations we will use to satisfy these factors are: 

<div style="display: flex; justify-content: center; gap: 10px;">
  <img src="/Portfolio/assets/images/IMG_3337.png"
       style="width: 32%; height: auto; object-fit: contain;">
  <img src="/Portfolio/assets/images/IMG_4709.png"
       style="width: 32%; height: auto; object-fit: contain;">
  <img src="/Portfolio/assets/images/IMG_1086.png"
       style="width: 32%; height: auto; object-fit: contain;">
</div>

All of these factors rely on the cross-sectional area of the members. Deflection and FOS rely directly on area, and buckling relies on the moment of inertia, which is tied to area. Given that all 3 of these factors need to be satisfied, I programmed the Excel sheet with their individual equations and a final box (highlighted in pink), that lets you know if every member meets that condition. To change the cross-sectional area, we can change the dimensions of the I-beam. All the cells are connected, so after editing the I-beam dimensions, the area updates automatically. 

For buckling, I only considered members in compression, because buckling doesn't happen in tension. 

Here is what the spreadsheet looks like:

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_6609.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div>


<div style="display: flex; align-items: center; gap: 20px;">
  <img src="/Portfolio/assets/images/quiz 4r.png"
       style="width: 40%; height: auto; object-fit: contain;">
  <div style="flex: 1; text-align: left;">
   To find the area, I changed the dimensions of the I-beam until all conditions were met, and then I tried to make A as small as possible while still upholding the conditions. The bridge is more efficient if it weighs less, because a bridge that weighs less has a smaller self-weight force.  

The final cross-sectional area is 492 mm^2. The I-beam is structured as shown to the left. 
  </div>
</div>

Now that we have determined the cross-sectional area of the I-beam. We need to take self-weight into account. In order to account for self-weight, we will start by finding the mass of each beam by multiplying the cross-sectional area by the length and then multiplying by the density. Then, to find the weight, we will multiply by g=9.81 m/s^2. After finding the weight of each beam, we must divide it by 2 and give half to each joint. This is because in a truss, forces only act at joints. Now that we have new forces acting on the joints, we will use the method of joints again to recalculate the member forces. 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_1100.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div>


After finding the member forces with self-weight, we will replace N(member forces) in our table with the new values and check that the conditions are still met. 

<div style="text-align: center;">
  <img src="/Portfolio/assets/images/IMG_9838.png"
       style="width: 100%; height: auto; object-fit: contain;">
</div>



The conditions are still met! That means that our bridge meets all the requirements.







