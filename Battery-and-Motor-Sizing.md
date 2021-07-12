## BATTERY SIZING
|Sl .no|Components|Quantity|Voltage|Current|Total current|
|------|----------|--------|-------|-------|-------------|
|1|Arduino|1|5V|100mA|100mA|
|2|Buzzer|1|5V|30mA|30mA|
|3|DC motor (60 rpm) |2|12V|300mA|600mA|
|4|LCD screen|1|5V|100mA|100mA|
|5|LED|1|5V|50mA|50mA|
|6|PIR sensor|2|5V|40mA|80mA|



**Power supply to the system :** Adapter

12V 600mA : 5V 432mA

F.O.S = 1.2

12V 720mA ; 5V 432mA

The design specifications include adapter of 12V 1A or 5V 0.5A .


##Motor Sizing

Dimensions of Spool= 12cm * 9cm * 9cm

Diameter of Spool= 9cm = 0.09m

Mass= 300gm = 0.3kg

Coefficient of Friction (COF)= 0.4

Factor of Safety (FOS)= 1.5


Force= Mass * COF * 9.8

     = 0.3 * 0.4 * 9.8 

     = 1.176 N


Torque= Force * radius 

      = 1.176 * 0.045

      = 0.05292 Nm

Torque= 0.05292 * 100/9.8 
       
      = 0.54 kg

**Torque**= Torque * FOS

      = 0.54 * 1.5

      = 0.81 kg cm


Hence, DC motor of 12V 100rpm is suitable.