```
# -*- coding: utf-8 -*-
 
import socket # Pack of standardized fonctions for communication, based on the socket concept: an app can be plugged to a network and thus communicate with other apps through this network.
import select
import time

from ubigate import logger

from marmitek.sensors import motion_signal, door_signal


# defines a socket "Sock" to the announced Mochad IP&port
def _init(): 
    # TODO Put the config in the config file
    MOCHADHOST = "127.0.0.1" #network address
    MOCHADPORT = 1099 #network port

    while True:
        try:
            Sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM) #Creates a new socket using the given address family (AF_INET, defines the way addresses will be written in the future) and socket type (SOCK_STREAM)
            Sock.connect((MOCHADHOST, MOCHADPORT)) #Connects to a remote socket at MOCHADHSOT (IP address) & MOCHADPORT (port)
            Sock.settimeout(10) # It has 10 seconds max to answer, otherwise error raised
            logger.debug("Successfully connected to Mochad") #displays that
            return Sock 
        except socket.error as e:
            Sock.close() #closes the socket created
            logger.error("Unable to listen from Mochad : %s" % e) #display that
            time.sleep(5)


# recieves and organizes the signals recieved from the socket
def read_from_mochad():
    while True:
        Sock = _init() # defines a socket "Sock" to the announced Mochad IP&port
        try:
            data = Sock.recv(1024) # recieves data from the socket 
            line = repr(data).strip("b'") 
            lines = line.split('\\n') # met données sous forme: "bonjour j'ai faim \n je m'appelle Laure" --> ['"bonjour j\'ai faim ', ' je m\'appelle laure"']
            yield lines # as long as True, displays the lines one by one
        except socket.timeout:
            logger.warning("Will try to reconnect to mochad")
        finally:
            Sock.shutdown(2) 
            Sock.close() #Once data recieved, closes the socket

#Returns all signals corresponding to a couple (signal, timezone)
def gather_data(signal, timezone):
    signal_types = [motion_signal, door_signal] #imported from marmitek.sensors

    for checker in signal_types: 
        data = checker.matches(signal, timezone) # using functions "matches" from door_signal.py and motion_signal.py
        if data is not None:
            return data # returns data = formatted signal (type, sensor, sensorkind, value, date) 
    return None

# Registers all the events in lastDoorEvents list
def run(timezone):
    lastDoorEvents = {} #creates an empty dict filled with (sensor: value)
    for lines in read_from_mochad(): #takes signals extracted from socket
        for signal in lines[:-1]:  #takes each line one by one 
            logger.debug('Signal received: %s' % signal)  #display "signal received"
            data = gather_data(signal, timezone) #Returns formatted signal (type, sensor, sensorkind, value, date) corresponding to the raw signal (signal, timezone)
            if data is None:
                continue

            if(data['sensorKind'] != 'door' or #if the data doesn't come from the door sensor or
               lastDoorEvents.get(data['sensor'], "") != data['value']): # if two signals in a raw are not the same (two times OFF). data[sensor] = the sensor; data[value] = the signal; 
                lastDoorEvents[data['sensor']] = data['value'] #registers value corresponding to sensor in lastDoorEvents
                yield data

```