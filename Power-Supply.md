#Design
##Key design parameters
* 2x 0-24v Outputs
    * 50mA MAXIMUM for each output
* +12v, -12v, +5v, -5v, +3.3v and -3.3v accessible rails
    * 10mA MAXIMUM for each rail
* Draws power from 240v, 50Hz wall output
* Isolated between wall and output

##EMI Filtering
An EMI filter is required before recitifying the AC signal

##AC/DC Conversion

##Switcher Topologies (Isolated topologies)
###Flyback Converter
![Flyback & Forward Converter Schematic](https://i.imgur.com/W6nuqNg.png)

###PWM Controller

###Feedback

###Error detection (Voltage)

###Error detection (Current)

#Schematics
The developed schematic are shown below

##Key Components
* [PWM Chip - TL494](http://www.digikey.com.au/product-detail/en/texas-instruments/TL494IDR/296-24387-1-ND/2051878)
* [Transformer]()
* [Optoisolators]()


#Development
The circuit schematic shown above was constructed on Verobaord.

##Issues

#Evaluation & Testing