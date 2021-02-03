 #  AUTOMATIC STAMPING MACHINE
![](https://github.com/A-Division-2020-2021-Odd/Repo09/blob/main/Screenshot_20210201-094546.jpg)

#   NEED STATEMENT:

The process of stamping/printing on the sweets is manual in the packaging marts.Continous manual stamping requires lot of effort and results in fatigue.To overcome this problem ,the Mart is in need of automatic stamping machine which can stamp designs on sweets.

# INTRODUCTION:

The convinient method for object stamping is manual,it is very time consuming and in non-automatic form.Continous stamping or printing results in hand fatigue requires lots of efforts and also affects the accuracy to result so the manual method must be replaced by PLC Automation. Automatic stamping of object has recieved significant attention because automatic stamping is reliable and reproducible.this not only reduce manual effort but also gives more time for marketing also prevent danger which might occur when human being works in hazardous environment.Automation greatly improves the profiit and productivity,it is very scalable.

# Importance of stamping machine.


   
The main motive of the project is to create better employment for the disabled.
A stamping press is a metal working machine tool used to shape by deforming it .
from ancient time the process of stamping is done manually.
If  stampimg machine is used in Bakery to stamp sweets it reduces work of the workers and also does work more than workers.
Stamping machine also works more faster than human beings.


# ACTUAL PROBLEM.

A manufacturing process can be defined as altering the configuration or shape of raw material and/or previously manufactured components with a combination of equipment, tools, and operators to create a new product. Over time, any manufacturing process becomes vulnerable to alteration through wear and misuse of the equipment or changes in the raw materials or components used, which ultimately can lead to process failure.
Stamping can be used to determine why a manufacturing process fails to produce the desired result.
Finally, it is essential that the process variables be understood. All manufacturing processes have variables; some are controlled within the process, and some are not. These variables must be identified for the process being studied:
1. Controlled variables include the capabilities of the tools and equipment used in the process. When these are known, and the process result indicates that the deviations exceed the allowable limits for the tools or equipment, then a possible cause has been found.
2. Uncontrolled variables include raw material and component variations, as well as operator error. Although these variables most often are responsible for creating problems, they are frequently overlooked. Consequently, causes of problems often are diagnosed incorrectly.




# SOURCE OF INFORMATION.

.Internet.

.youtube.'




# ABOUT THIS PROJECT.

All product automation processes require labeling or stamping as a last step to brand the finished product. Different types of products require different types of labeling/stamping mechanisms. Here we demonstrate a complete stamping/labeling system that stamps the logo on a square product as it moves on a conveyor. The system consists of a conveyor belt driven by a motor. The conveyor is used to lead the product to the stamping base. Once the product reaches the stamping base, the stamping assembly is active which is a combination of 2 pneumatic pistons integrated with a stamp. The stamping assembly presses the stamp on an inkpad and then moves to stamp the ink label onto the product. After this the product is push on towards the second conveyor belt and separated out of the system into a tray. The system is powered by a PLC and integrated with proximity sensor to detect product. The PLC is used to detect product at each stage, move the product through the system by operating the conveyors accordingly, operate stamping mechanism and then move the product to the final tray.






##  TEAM NO- 09

##  ROLL NUMBERS-116,108,119,127

##  NEED STATEMENT -AUTOMATIC STAMPING MACHINE.


 |Sl.No|Describe solution and principle|List the Mechanical components|List the Electronic components|List is functions|
 |-----|-------------------------|-------------------------------|------------------------------|------------------------------|-----------------|
|01|Working principle; when the start button of electric motor  were switched on .motor drives the roller which runs on  the convenyer belt . The compressed air entered the system and passes .|Plastic wheels, DC motor,Stamping tool.,Roller,Screws bolts|Battery.,Pneumatic actuators,Pneumatic fittings,Sensor,Programming software |This product do the continuous operation and also page wise operation.|
|02|They have used plc to detect good product and used conveyer belt to transform the products before stamping the product. |Circular disk ,Motor,Connecting levelers,Stamping tool,Supporting frames solenoid|plc,DC jack,DC pin ,jumper wires, Arduino,terminal blocks|The machine first pushes product and stamps the product and next pushes the product and the process will be continued|
|03|*Assuming all the contacts available are of Normally Opetype.*Push Buttons to Start and Stop the process in case of malfunctionin*Conveyor Motor to move the part from position 1 to 2 and after stamping, 2 to *The principle on which it  isThe stamping assembly presses the stamp on an inkpad and then moves to stamp the ink label onto the product. After this the product is push on towards the second conveyor belt and separated out of the system into a tray. The system is powered by a PLC and integrated with proximity sensor to detect product|*conveyer belt|Battery                *Dcmotor,*plc,*programming device|*The dc motor supplies power to the conveyer belt by using the battery *plc is main component used  it mainly works on paper feeding mechanism *proximity sensors are included|
|04| This solution is available on youtube. It is a simple stamping machine works with a DC MOTOR, a POWER BLOCK and a BATTERY.|1.PULLEY,2.SHAFT|1.DC MOTOR,2.POWER BLOCK,3.BATTERY|1.DC MOTOR : It is used for the rotation of pulley for stamping.,2.POWER BLOCK: It is used to distribute an electrical circuit from a single input source to several devices in the circuit to reduce the usage of more wires.,3.PULLEY: It is used to move stamp between stamp pad and the stamping  site.,4.SHAFT: It is used to rotate the pulley for stamping.,5.BATTERY: It is used to supply power to the circuit|
|05|This solution is available on youtube. This machine works on Skotch Yoke mechanism and paper feeding mechanism. It works with DC MOTOR, PULLEY and a BATTERY.|1.PULLEY,2.SHAFT|1.DC MOTOR,2.BATTERY|1.DC MOTOR: It is used to rotate the shaft connected to pulley.,2.BATTRY: It is used to supply power to the circuit.,3.PULLEY: It is used to move the stamp between stamp pad and stamping site.,4.SHAFT: It is connected between DC MOTOR and PULLEY . It is used to rotate the PULLEY.|
|06|Its a simple automatic stamping machine based on pnuematic and hydric systems where Arduino and steeper motor are the main components.its on usual video from youtube.|Belt,pulley,solenoid,small pulley|,stepper motor,Arduino nano,Terminal blocks, jumper wires|Belt : used to link two or more rotating shafts mechanically .,Pulley:designed to support movement and redirect tension,Arduino:it is an open source micro controller based on microchip ATmega.328p has digital analoge input/output pins , stepper : DC motor rotates one step at a time|
|07|Its a simple automatic stamping machine,which works only on pnuematic system.This video is available on youtube|conveyer belt,rollers,motor,pnuematic pipes,plc,ladder logic, sensor|DC motor,proximiaty sensors |In this case the main componenet are plc and proximately sensor .It mainly works on Ladder logic.|


## List of componenets and sub-components  Used for the project with the detailed information About the working principle , construction,interaction aspects .
|SI.NO|Componenets/parts uses|mechanism and principle identified|pictures|
|-----|----------------------|----------------------------------|--------|
|01|Arduino Mega|What is Arduino? Arduino is an open-source electronics platform based on easy-to-use hardware and software. Arduino boards are able to read inputs - light on a sensor, a finger on a button, or a Twitter message - and turn it into an output - activating a motor, turning on an LED, publishing something online.|      |
|02|servomotor|Servo motor works on the PWM ( Pulse Width Modulation ) principle, which means its angle of rotation is controlled by the duration of pulse applied to its control PIN. Basically servo motor is made up of DC motor which is controlled by a variable resistor (potentiometer) and some gears|   |03|Stepper motor|The basic working principle of the stepper motor is the following: By energizing one or more of the stator phases, a magnetic field is| generated by the current flowing in the coil and the rotor aligns with this field. ... When coil B is energized, the rotor rotates clockwise by 60° to align with the new magnetic field.|   |
|04|jumper wires|Jumper wires are simply wires that have connector pins at each end, allowing them to be used to connect two points to each other without soldering. Jumper wires are typically used with breadboards and other prototyping tools in order to make it easy to change a circuit as needed. Fairly simple|  |
|05|Diodes|The most common function of a diode is to allow an electric current to pass in one direction (called the diode's forward direction), while blocking it in the opposite direction (the reverse direction). As such, the diode can be viewed as an electronic version of a check valve.|   |
|06|Pneumatic actuators|Pneumatic actuators use instrument air pressure to apply force on the diaphragm to move the valve actuator and then to position valve stem. The following photograph shows a cut-away control valve, with a pneumatic diaphragm actuator mounted above the valve body.|  |
|07|IR Sensors|Active infrared sensors both emit and detect infrared radiation. Active IR sensors have two parts: a light emitting diode (LED) and a receiver. When an object comes close to the sensor, the infrared light from the LED reflects off of the object and is detected by the receiver.|  |

## The Mechanism Behind the working of stamping machine .

Stamping (also known as pressing) is the process of placing flat sheet metal in either blank or coil form into a stamping press where a tool and die surface forms the metal into a net shape. Stamping includes a variety of sheet-metal forming manufacturing processes, such as punching using a machine press or stamping press, blanking, embossing, bending, flanging, and coining.[1] This could be a single stage operation where every stroke of the press produces the desired form on the sheet metal part, or could occur through a series of stages. The process is usually carried out on sheet metal, but can also be used on other materials, such as polystyrene. Progressive dies are commonly fed from a coil of steel, coil reel for unwinding of coil to a straightener to level the coil and then into a feeder which advances the material into the press and die at a predetermined feed length. Depending on part complexity, the number of stations in the die can be determined.

Stamping is usually done on cold metal sheet. See Forging for hot metal forming operations.

## Reference


 01) https://youtu.be/s0hUzyspu7Y
 02) https://youtu.be/ZdLs4QHct60
 03) https://youtu.be/aDD_xUXMlhs
 04) https://youtu.be/G_fBNyPI6rU
 05) https://youtu.be/FwiGPVqmz78
 06) https://youtu.be/ZdLs4QHct60|
 07) https://youtu.be/5QRKnYz4QP4|



                                                       



