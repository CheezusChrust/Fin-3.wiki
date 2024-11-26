### This section will cover the very basics of the Fin 3 tool, and contains information you probably want to know.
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

Drag is very similar and looks near identical to the lift equation - `D = Cd * A * 0.5 * r * V^2`.

# Angle of Attack
Angle of attack is simply the angle between the wing's chord line (its "forward" direction) and the incoming airflow.
<img src="https://github.com/user-attachments/assets/5a847830-e361-4d64-8e80-921aaa69cb69" width="50%" height="50%">
This angle, and the type of wing used, are what determines the coefficients of lift and drag for Fin 3.
<br>
<img src="https://github.com/user-attachments/assets/8e69cb63-da05-411d-92e6-c73eadb26feb" width="512" height="512">