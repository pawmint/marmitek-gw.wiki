```
# -*- coding: utf-8 -*-
#!/usr/bin/env python


from marmitek import mochad_reader

from ubigate import Ubigate, logger

# Creating a gateway for a sensor marmitek: receiving the signals, and pushing them to buffer with their (house, topic, signal).

def main():
    gate = Ubigate('marmitek-gw', 
        default_file= 'resources/conf.json.default')
    	
            #creates object UbiGATE (name=marmitek-gm, default_file=conf.json.default)

    logger.info("Starting application")
    logger.debug('Timezone: %s' % gate.timezone)

    for data in mochad_reader.run(gate.timezone): #Registers all the events from socket in lastDoorEvents list (calls method run from mochad_reader)
        #if type of data not recognized, looks for sensor identification
        if data['type'] != 'error':
            try:
                data['house'] = gate.find_house(data['sensor']) #finds house corresponding to a sensor (method defined in UbiGATE Library/UbiGATE/gate.py (utils))
            except KeyError:
                logger.warning("Unknown sensor: %s" % data['sensor'])
            #else if no exception define house prefix     
            else:
                # if it's a door signal, save prefix = house['prefix']
                if data['sensorKind'] == 'door': 
                    for house in gate.config['houses']: # have a look at every house in gate.config
                        if house['id'] == data['house']: # data['house'] defined above. Compare it with every house[id]
                            prefix = house['prefix'] #we now know from which house the signal comes, and designate it with its "prefix" (code of the house)
                            break
                #if not a door signal, save prefix = ""
                    else:
                        prefix = ''
                        
            # appends prefix to data['sensor'], which is necessary because the signal from door sensors give no information about the house, to the contrary of motion sensors:  
            #if signal comes from door sensor, data['sensor'] = house 2 + door sensor 1
            #if signal doesn't come from door sensor, data['sensor'] = motion sensor 4'''

                    data['sensor'] = prefix.lower() + data['sensor'] 

                topic = "/marmitek/sensor/%s" % data['sensor'] #names the topic of the message after its previous analysis
                gate.push(data['house'], topic, data) #pushes the mqtt with the house name, the topic and the signal


if __name__ == "__main__": # main will be launched only if you click on it, not if you just import in in some other file
    main()
```