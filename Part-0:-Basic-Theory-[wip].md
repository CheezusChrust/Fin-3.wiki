This section will cover the very basics of the Fin 3 tool, and contains information you probably want to know.
Forget everything you know about Fin 2, and quite possibly any other fin tools, as they work far differently from this one.

If you already know how airfoils work, you can skip this section.

# The Lift/Drag Equations
Fin 3 approximates lift and drag based on the physical dimensions of the surface that it is applied to, unlike Fin 2 which based its forces on the prop's mass.

Lift is generated in Fin 3 based on the lift equation `L = Cl * A * 0.5 * r * V^2`, where:
- `L` is the lift produced, in newtons.
- `Cl` is a dimensionless number based on the wing itself, essentially its efficiency at its current angle of attack (angle relative to the airflow).
- `A` is the area of the wing, in square meters.
- `0.5` is a dimensionless constant, and `r` is the air density. For our purposes these can be ignored.
- `V^2` is the air velocity, in meters per second, squared.

When only taking into account the values that change, you get `L = Cl * V^2`. This means that, in level flight, lift scales quite quickly - if your airspeed doubles, the lift produced will increase by *4 times*.

The drag equation is nearly identical to the lift equation - `D = Cd * A * 0.5 * r * V^2`.

# Angle of Attack
Angle of attack is simply the angle between the wing's chord line (its "forward" direction) and the incoming airflow.
<br>
<img src="https://github.com/user-attachments/assets/5a847830-e361-4d64-8e80-921aaa69cb69" width="50%" height="50%">
<br>
This angle, and the type of wing used, are what determines the coefficients of lift and drag for wings in Fin 3.

To massively simplify a complex concept, smooth airflow over a wing gives it high lift and low drag.

As the angle of attack increases, the airflow reaches a point where it can no longer "stick" to the surface of the airfoil, causing it to stall.

Here is an aircraft in level flight:
<br>
<img src="https://github.com/user-attachments/assets/c97cf413-759a-47c3-9060-a44b2872986f" width="50%" height="50%">
<br>
And here is the same aircraft pitched past the airfoil's critical angle of attack (the point at which it stalls):
<img src="https://github.com/user-attachments/assets/cd6b57bf-03c8-400b-96ef-0cbea423e6ed" width="50%" height="50%">
<br>
Here's a real life example of a stalled airfoil - notice the turbulent air, which will cause a near total loss of lift and a huge increase in drag:
<br>
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/f2/1915ca_abger_fluegel_%28cropped_and_mirrored%29.jpg/1280px-1915ca_abger_fluegel_%28cropped_and_mirrored%29.jpg" width="50%" height="50%">
<br>
One more image, showing flow separation as the angle of attack increases:
<br>
<img src="https://github.com/user-attachments/assets/dd0034d8-e72d-4b9d-9b96-708132ca6406" width="25%" height="25%">
<br>

# Why does this matter to me?
Fin 3 has a rough approximation of stalling implemented, making use of lookup tables based on data from real airfoils. It's not perfect, but it's better than most old fin tools out there. Here's an example of the lift and drag curves for the symmetrical airfoil in Fin 3.
<br>
<img src="https://github.com/user-attachments/assets/8e69cb63-da05-411d-92e6-c73eadb26feb" width="512" height="512">
<br>
As you can see here, the symmetrical airfoil is most effectively used at an angle of attack below around 15 degrees. Past that, drag massively increases and lift begins to decay.