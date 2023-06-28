# 6.1 Motor Selection
## 6.11 For DC MOTOR

#### Coefficient of friction between Acrylic sheet and Foam sheet is 
           =0.5

#### Acrylic Sheet (Lift car)
      Dimensions =4 inch*4 inch* 4 inch
      Volume     =64 inch^3
       Mass      =1.19*64 
                 =76.16 g= 0.03 kg

##### Total Mass 
                 =Weight of acrylic sheet(lift car) + we
                 =0.200+0.01+0.04+0.0575+0.01919
                 =0.3266 kg
#### Force Calculation
       Force      =m*g*u
                 =0.3266*9.8*0.35
                 =1.12 kgms^-2


##### By Converting Force to Newton
      Force       =m*g*u*9.806
                  =1.12*9.806
                  =10.98 Newtons
#### Torque Calculation
      Torque      =f*r
                  =10.98*0.015
                  =0.1647 N-m

##### By multiplying with FOS
      Torque        =f*r*fos
                  =0.1647*1.5
                  =0.247 N-m

##### By Converting to kg-cm
    Torque         =f*r*fos/0.098
                  =0.247/0.098
                  =2.5 kg-cm

      Therefore 60rpm motor is selected.


# 6.12 For DC MOTOR(ROLLER)

#### Mass of Roller
                 =230 gms=0.23 kg
#### Mass of Acrylic Rod
                =30 gms=0.03 kg
#####   Total Mass  
                =Mass of Roller + Mass of Acrylic Rod
                =0.23+0.03
                =0.26 kg
#### Force Calculation
      Force     =m*g*u
                =0.26*9.8*0.35
                =0.8918 gms^-2

##### By Converting Force to Newton
      Force      =0.8918*9.806
                 =8.744 Newtons
#### Torque Calculation
     Torque      =f*r
                 =8.744*0.02
                 =0.1748 N-m

##### By Multiplying with Fos
     Torque       =f*r*fos
                  =0.1748 *1.5
                  =0.2623 N-m
##### By converting to kg-cm
    Torque        =0.2623/0.098
                  =2.67 kg-cm
 Therefore 60rpm motor is selected.

## 6.2 Adaptor Selection
## 6.2.1 For Dc Motor
|||||
|-|-|-|-|
|12v|Qty|Current|Total current|
|60rpm|2|300*2 mA|600 mA|


##### By Multiplying FOS
   Total Current
                   =600 mA*1.2
                   =0.720 A
  Therefore we require 12v,1a Adaptor.

## 6.2.1 For Arduino 
|||||
|-|-|-|-|
|9v|Qty|Current|Total Current|
|Arduino|1|20|20 mA|

##### By Multiplying FOS
   Total current 
                  =20 mA*1.2
                  =0.024 A
   Therefore we require 9v,1a Adaptor.