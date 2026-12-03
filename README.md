# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Step 1: Create the arch profile sketch 
Click Create Sketch on the front plane (XZ). Use Center Diameter Circle to draw a Ø220 circle (R110) at the origin, then use Center Rectangle to draw a 120 × 120 square centred on the origin. Use Trim to remove the lower half, so that only the upper half of the circle with a 120 wide and 60 high tunnel opening remains. Lock the sizes with Sketch Dimension (press D)

Step 2: Extrude the arch 
Click Finish Sketch and press E (Extrude). Select the arch profile, set Direction to Symmetric, enter a Distance of 150/2 so that the total width is 150 mm, set Operation to New Body, and click OK.

Step 3: Drill the top hole 
Click Create Sketch on the top of the arch and draw a Center Diameter Circle of Ø20 at the origin. Click Finish Sketch, press E, enter a Distance of 150 mm, and set Operation to Cut. This drills through the 50 mm thick arch top.

Step 4: Sketch the foot 
Click Create Sketch on the XY (top) plane. Draw a Center Diameter Circle of Ø120 (R60) with its centre 150 mm from the origin along the X axis, and a concentric Ø40 circle for the foot hole. Draw two lines tangent to the Ø120 circle back to the side of the arch, close the profile, and Trim the circle inside it. Lock the sizes with Sketch Dimension.

Step 5: Extrude the foot 
Click Finish Sketch and press E. Select the foot profile (leaving out the Ø40 hole), enter a Distance of 30 mm, and set Operation to New Body.

Step 6: Mirror the foot 
Go to Create > Mirror. Set Object Type to Bodies, select the foot body as the Object and the YZ plane as the Mirror Plane, set Operation to New Body, and click OK. This creates the second foot on the opposite side.

## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:
<img width="1017" height="705" alt="Screenshot 2026-12-03 225545" src="https://github.com/user-attachments/assets/eefab325-508f-41e8-9d02-40cfef00dae2" />

## RESULT:
Thus, 3D model is created from orthographic projection.



