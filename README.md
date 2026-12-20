# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:04-11-2026

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. I started Autodesk Fusion 360 with a fresh design, picked the 
Top view (XZ plane), and went into Create Sketch. 
 
2. Through the origin, I laid down one horizontal and one vertical 
reference line. Along the horizontal line, I placed a point 35 mm 
to the left and another 35 mm to the right of the centre, which 
would locate the end holes. 
 
3. At the centre, I sketched a Ø50 mm circle using the Center 
Diameter Circle tool. Around each of the two marked points, I 
drew an outer Ø30 mm circle (R15) and put a Ø12 mm circle 
inside it. I then fixed all these sizes with the Sketch Dimension 
tool.
<img width="752" height="826" alt="image" src="https://github.com/user-attachments/assets/8e483f94-ddc0-4e20-9d6f-651d063eae73" />

4. Next, I used the Line tool to join each outer Ø30 mm circle to the 
central Ø50 mm circle, one line along the top and one along the 
bottom. Tangent constraints at the contact points gave smooth, 
flowing connections.
<img width="552" height="680" alt="image" src="https://github.com/user-attachments/assets/3348f302-f56a-46c2-8295-6f370af5101b" />

5. I cleaned up the sketch by trimming the leftover circle and line 
portions, so only the outer profile remained and both Ø12 mm 
holes stayed open. With the outline complete, I clicked Finish 
Sketch.

6. I opened Extrude, picked the base profile (not the two Ø12 mm 
holes), and entered 10 mm to create the base plate.

7. On the plate’s top face, I began a new sketch and picked the 
central Ø50 mm circle. I finished the sketch and extruded it 18 
mm with Join, building the cylinder and raising the overall height 
to 28 mm.

8. I sketched on the top face of the cylinder and drew a Ø20 mm 
circle at the centre with the Center Diameter Circle tool. After 
finishing, I applied Extrude with Cut and Through All to form the 
centre hole.

9. On the same top face, I started one more sketch with a centred 
Ø30 mm circle. Once finished, I ran Extrude with Cut at a depth 
of 6 mm to form the counterbore.
<img width="582" height="580" alt="image" src="https://github.com/user-attachments/assets/14750609-7da0-4f84-9d7a-19fe70ee5b65" />

10. Switching to the Front view (XY plane), I started a sketch and 
drew a Ø6 mm circle on the vertical centreline, placed 12 mm 
down from the top of the cylinder. Then I finished the sketch.
 
11. I applied Extrude with Cut so the side hole travelled inward 
and broke into the centre hole.

12. I went over all the dimensions: Ø50 mm, the Ø30 mm 
counterbore at 6 mm deep, the Ø20 mm centre hole, two Ø12 
mm holes, the Ø6 mm side hole, R15 mm, 70 mm between the 
end holes, 10 mm base thickness, and 28 mm total height. After 
that, I saved the model under the required file name.

13. Lastly, I went to the Drawing workspace and set up an 
ISO-standard drawing. I placed the Top, Front, Right Side, and 
Isometric views, and added a section view of the Front view to 
reveal the internal holes. I then applied the required dimensions, 
checked the drawing, and saved it.
## INPUT:
<img width="781" height="705" alt="image" src="https://github.com/user-attachments/assets/31344871-fad9-4fbe-b995-e7132f91d109" />

## OUTPUT:
<img width="1007" height="713" alt="image" src="https://github.com/user-attachments/assets/9cc5dc78-76e4-416f-8b77-ccfd45532faf" />


## RESULT:

Thus, the cut section for solid model is created.

