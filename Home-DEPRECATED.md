# Presentation of the Gateway

## Macro presentation

The gateway is the whole system catching the sensors' signals, treating them, transforming them into events and transferring those to the Cloud.



![Global architecture](https://github.com/pawmint/techntuts/blob/gh-pages/images/architectureproject.png?raw=true)



The UbiGATE Gateway includes several modules:

* The sensors capture de signals and send them to the Gate.
* The Gate is an object instanciated by the UbiGATE Library, which receives the signals, translates them, and send them to the next module.
* The next module is the broker: since we use the MQTT protocol for the Gate-Cloud communication, a broker is required to handle the publish&submit plateform. 



![Global architecture](https://github.com/pawmint/techntuts/blob/gh-pages/images/ArchiUbigate.png?raw=true)



* Finally, the UbiGATE Library allows to create and manage the gates. 


![Interaction](https://github.com/pawmint/techntuts/blob/gh-pages/images/interactionlabmarm.png?raw=true)



## Micro presentation



Here is the detail of the inside architecture of the UbiGATE library and the marmitek gateway. These drawings aim to show the different files these modules are made of, and how there functions are articulated with another.

### Marmitek Gateway

![marmitekgw](https://github.com/pawmint/techntuts/blob/gh-pages/images/marmigate.png?raw=true)