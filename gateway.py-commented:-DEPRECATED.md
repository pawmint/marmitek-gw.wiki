The gateway.py has one method, main, which creates a gateway for a marmitek sensor, pulls the events from Mochad, identify them and push them to the buffer with (house, topic, signal 

**def main():**
Creating a gateway for a sensor marmitek (UbiGate object instanciation): receiving the signals, and pushing them to buffer with their (house, topic, signal).

* Creates object UbiGATE (name=marmitek-gm, default_file=conf.json.default)

* Registers all the events from socket in lastDoorEvents list (calls methods run from mochad_reader)

* If type of data not recognized, looks for sensor identification and finds house corresponding to a sensor (method utils from gate.py)

* If it's a door or motion signal, check if it already exists. Appends prefix to data['sensor'], which is necessary because the signal from door sensors give no information about the house, to the contrary of motion sensors:  

1 if signal comes from door sensor, data['sensor'] = house 2 + door sensor 1

2 if signal doesn't come from door sensor, data['sensor'] = motion sensor 4

* Creates the topic, which will be the tunnel to the buffer, and pushes the signals through it 