#Design

##Key design parameters

* 2x 0-24v Outputs
    * 50mA MAXIMUM for each output
* Ideal: +12v, -12v, +5v, -5v, +3.3v and -3.3v accessible rails
    * 10mA MAXIMUM for each rail
* Draws power from 240v, 50Hz wall output
* Isolated between wall and output

##EMI Filtering
An EMI filter is required before recitifying the AC signal

##AC/DC & DC/DC Conversion
##Rectifier
A basic full bridge rectifier is used to convert the AC wave into a DC wave. A filtering capacitor was used to 

##Switcher Topologies (Isolated topologies)
![Flyback & Forward Converter Schematic](https://i.imgur.com/W6nuqNg.png)

![Push-Pull & 2-Switch Forward Converter Schematics](https://i.imgur.com/RMeFShp.png)

![Half-Bridge & Full Bridge Converter Schematic](https://i.imgur.com/U83yE23.png)

These are the typical typologies that are commonly utilised in isolated power supplies, the table below displays the typical power, characteristics and application of each topology.

![Table for topologies](https://i.imgur.com/M6UFPcy.png)

Source for images and tables can be seen in this [link](https://youtu.be/gq-0ZpcGm8E?t=939) by Optimum Design Associates, ~14min.

Therefore since I am not interested for a power supply which is operating at higher than 200W for my first design I will be looking at designing a SMPS based off of the Flyback Converter.

###PWM Controller

###Feedback

###Error detection (Voltage)

###Error detection (Current)

#Schematics
The developed schematic are shown below

##Key Components

* PWM Chip - [TL494](http://www.digikey.com.au/product-detail/en/texas-instruments/TL494IDR/296-24387-1-ND/2051878)

* [Transformer]()

* [Optoisolators]()


#Development
The circuit schematic shown above was constructed on Verobaord.

##Issues

#Evaluation & Testing