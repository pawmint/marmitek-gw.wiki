# The mochad_reader.py creates a socket to listen to mochad, pulls and gathers the data

**def _init() :** 
defines a socket "Sock" to the given Mochad IP & Port
    MOCHADHOST = "127.0.0.1" #network address
    MOCHADPORT = 1099 #network port

**def read_from_mochad() : **
recieves and organizes the signals recieved from the socket

**def gather_data(signal, timezone) :** 
gathers returns data from door_sensors or motion_sensors with their time stamp

**def run(timezone):**
registers all the events in lastDoorEvents list