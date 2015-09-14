Motion_signal.py and door_signal.py are built the same way: 

Takes the raw signal of any sensor as an input. If signal is a door sensor type of signal, it matches the signal with an expected pattern and transforms it into a formatted signal (type, sensor, sensorkind, value, date). If it's not a door sensor type of signal, the output is empty.


For example, it returns:

```
{
   'type':'event'

    'sensor':'sensor1:sensor2:sensor3'

    'sensorKind':'door'

    'value': 'ON'

    'date': wednesday 3 june 2015 17:48 

} 
```