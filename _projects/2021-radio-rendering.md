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

For Statics, we were asked to create a truss bridge that is meant to hold a 30KN distributed load, to replicate that of a pedestrian bridge. We were given design parameters connected to the width, height, and length of the bridge. Our goal is to design a bridge that supports the pedestrians, with a FOS=2, while also taking the self-weight of the bridge into consideration. In order to make sure the bridge is safe, we will check FOS, maximum deflection, and buckling for the compressed members. 

First. I designed the bridge. The given parameters were 12m long, and 2-3 m tall. When designing my truss, I decided to use triangles because the are known to be the srtongest shape for bridges. See design below:

![Shaded rendering of earlier version]({{ "/assets/images/IMG_1089.jpeg" | relative_url }}){: .inline-image-r style="width: 200px"}

Second. We will start by finding the total deflection of the beam. The total deflection must be less than 25 mm. To determine total deflection, we will use the unit load method. The formula is below. N= member force due to actual loading, n= member force due to unit loading, L= member length, A= area, E = Young's modulus. 

<div style="text-align: left;">
  <img src="/assets/images/PHOTO.jpeg"
       style="width: 30%; height: auto;">
</div>
ADDDD EQUN 

Third. We will start by finding N, the member force due to actual loading. We find the reaction forces on the truss and the forces in each 2 force members in the design. We will use the method of joints to do so. Because the bridge design is symmetrical, we only need to solve for half the forces, and then we can reflect over the y-axis. Notice that the truss is supported by a pin and roller. 

<div style="display: flex; gap: 15px; align-items: center;">
  <img src="/assets/images/IMG_1090.jpeg"
       style="width: 48%; height: auto; object-fit: contain;">
  <img src="/assets/images/IMG_1091.jpeg"
       style="width: 48%; height: auto; object-fit: contain;">
</div>
Now that we have an updated FBD with the reaction forces we can do method of joints.

<div style="text-align: center;">
  <img src="/assets/images/IMG_1093"
       style="width: 100%; height: auto; object-fit: contain;">
</div>

Fourth. We now have N. Now we have to find n, the member force due to unit loading. To do this we will replace the distributed load with a unit load of 1KN in the middle of the truss. Then we will solve for reaction forces and member forces using the same method as above. 

<div style="text-align: center;">
  <img src="/assets/images/IMG_1095.jpeg"
       style="width: 100%; height: auto; object-fit: contain;">
</div>

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

I was inspired by this old radio when I made this rendering:

![Photo of old radio]({{ "/assets/images/old-radio.jpg" | relative_url }}){: .inline-image-l}

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.

Aenean tincidunt aliquam arcu, in euismod dui dapibus eu. In placerat, mi et ultrices consequat, quam ligula cursus mauris, in semper neque nibh at est. Maecenas hendrerit dignissim porta. Phasellus nec fringilla dolor. Etiam efficitur nisi sit amet velit pharetra feugiat. Etiam ultrices turpis at leo semper, eleifend scelerisque neque malesuada. Aliquam molestie congue rhoncus. Donec blandit neque dolor, nec tristique mi pretium ac. Mauris tincidunt ullamcorper magna, nec pellentesque mi sagittis quis.
