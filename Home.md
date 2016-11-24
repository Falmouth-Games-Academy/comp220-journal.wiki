Welcome to the comp220-journal wiki!

##Procedural Generation of 3D Caves for Games on the GPU 
-http://julian.togelius.com/Mark2015Procedural.pdf- Here it uses the L system to make caves with various hallways and areas to it. It uses the l systems formula to make the a cave grow and expand off into different areas.


##Cellular automata for real-time generation of infinite cave levels 
- http://julian.togelius.com/Johnson2010Cellular.pdf - This is a link to a paper which discusses using generating a cave system. It works by going though a grid system and having 3 states that each square can be floor wall or rock. To define what each space should be it looks at the sections on the grid around it.

##A Brief History of Cellular Automata
-This paper talks about the history of cellular Automata and explains what it is. I am using it for generating my cave system as I am going to use it by running through a grids x,y and z access. It is good because it talks about the different variants of the system and issues surrounding it.

##A simple fluid solver based on the FFT
This fluid system sacrifices accuracy for speed and stability showing its more of a basic fluid than other more complex system. The fluid system is updated in four steps: Add force field, advert velocity, diffuse velocity and force velocity to conserve mass. The idea is to complete the first 2 in Spatial domain and the last in the Fourier domain. It concludes that it is still a basic 2d fluid system which can be done in 1 page of C but could easily be changed to be a 3d fluid system.
Link:http://www.dgp.toronto.edu/people/stam/reality/Research/pdf/jgt01.pdf  

