#Perlin noise
Many terrain generation algorithms tutorials (link to grey literature) are often linked
eventually to Perlin noise [1]. Though are often abstracted by adding on top of the
algorithm. Either way it is hard to ignore the impact of what his noise algorithm has
had on the computing scene, especially when it comes to both the movie and games
scene (reference a mine craft and movies that have used it for texturing). The patterns
produced by said noise can be modified for purposes such as procedural fire textures and
varying height maps for terrain and even cloud generation in its 3D form.
##Fractal based Terrain generation
One of the most popular methods of terrain generation is based on fractals [2]. The
paper goes into detail about how their algorithm “Fractal Nature” generates realistic
terrain and explains some of the steps required to make realistic terrain. the terrain
uses fractal turbulence to create a base layer of terrain before applying several different
erosion algorithms and texturing the remaining mesh based on the height of the terrain.
##Texturing terrain
Texturing terrain is a difficult task that has had many attemps in the past. One attempt
from the year 2000 by Dollner [3], see’s texturing interesting features such as roads,
buildings and various other topological features. He claims his techniques at the time
were also hugely beneficial to rendering the terrain based on the graphical limitations
of the time. He talks about how he used a hybrid shading method to allow for more
accurate lighting in areas that are close to the camera, as to give the viewer the illusion
of detailed shadows whilst having a large expansive piece of terrain to view.

##Modeling based on satellite imagery
In Mikuli˘ci´c’s paper [4], we see him procedurally model a Mediterranean island based
on common generation techniques mixed with satellite input. Although it is common
to just layer the satellite image onto the terrain, the paper claims that using procedural
generation of these textures and forestation gives a much more detailed representation
of the land when viewed up close. Because of this several military sims such as Arma 3
[5], have used similar modals to allow the simulation of an entire real world island to be
used in creating military strategies.
##Cloud Generation
One interesting use of perlin noise is to generate cloud scenes [6]. Dong claims that
clouds can be found being used in many applications “It can be found wide applications
in many domains such as special effects in movie, computer games, flight simulations,
etc.”[6]. And goes on to suggest methods of creating an algorithm that makes use of
Perlin noise to generate a realistic cloud scenery. Other methods of generating cloud
include simulating the physics of the cloud however this is currently still quite intensive
on graphical hardware and may affect real time performance if rendered in real time
which is why current physics based simulation has to be compiled in advance before use
in consumer products.
##Medical Research and Perlin noise
Other than the entertainment field perlin noise has also been used in medical research
[7]. Bizopoulos has used Perlin’s noise in an attempt to recreate blood vessel walls,
both inner and outer in an attempt to help visualize Coronary Artery Disease. This
inter linkage between video games and medical research has began to happen a lot other
the last decade due to the growing influence of using computer simulation in medical
research.
##References
[1] K. Perlin, “Improving noise,” in ACM Transactions on Graphics (TOG), vol. 21,
pp. 681–682, ACM, 2002.
[2] A. Cristea and F. Liarokapis, “Fractal nature - generating realistic terrains for
games,” in 2015 7th International Conference on Games and Virtual Worlds for
Serious Applications (VS-Games), pp. 1–8, Sept 2015.
[3] J. Dollner, K. Baumann, and K. Hinrichs, “Texturing techniques for terrain
visualization,” in Proceedings Visualization 2000. VIS 2000 (Cat. No.00CH37145),
pp. 227–234, Oct 2000.
[4] N. Mikuli˘ci´c and ˘Z. Mihajlovi´c, “Procedural generation of mediterranean
environments,” in 2016 39th International Convention on Information and
Communication Technology, Electronics and Microelectronics (MIPRO),
pp. 261–266, May 2016.
[5] “Arma 3.” [PC CD-ROM], 2013.
[6] W. Dong, X. Zhang, and C. Zhang, “Generation of cloud image based on perlin
noise,” in 2010 International Conference on Multimedia Communications, pp. 61–63,
Aug 2010.
[7] P. A. Bizopoulos, A. I. Sakellarios, D. D. Koutsouris, D. Iliopoulou, L. K. Michalis,
and D. I. Fotiadis, “Randomly generated realistic vessel geometry using spline
interpolation and 2d perlin noise,” in IEEE-EMBS International Conference on
Biomedical and Health Informatics (BHI), pp. 157–160, June 2014.