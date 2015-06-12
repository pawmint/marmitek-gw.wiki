motion_signal.py and door_signal.py are built the same way:

```
# -*- coding: utf-8 -*-
from datetime import datetime
import pytz
import re

from ubigate import logger


# input = raw signal from any sensor; 
# if signal is a door sensor type of signal --> output = formatted signal (type, sensor, sensorkind, value, date)
# else --> output = empty
         
def matches(signal, timezone):
    # sample matching input: 11/08 14:42:15 Rx RFSEC Addr: 7E:2D:00 \r
    # Func: Contact_normal_max_tamper_DS12A
    logger.debug('Checking door for signal "%s"' % signal)

    # the door signal should come from the sensor under this form (acquired from sensor)
    pattern = (r'^(?P<month>\d{2})/(?P<day>\d{2})\s'
               '(?P<hour>\d{2}):(?P<minute>\d{2}):(?P<second>\d{2})\s'
               'Rx\sRFSEC\sAddr:\s'
               '(?P<sensor1>[0-9A-F]{2}):(?P<sensor2>[0-9A-F]{2}):'
               '(?P<sensor3>[0-9A-F]{2})\s'
               'Func:\sContact_(?P<value>normal|alert)'
               '_(?:max|min)_(?:tamper_)?\w{2}\d+\w$\n*')
   
    regexp = re.compile(pattern) # puts pattern under a string form
    match = regexp.match(signal) # tries to match the pattern string form with the actual sensor signal received (in input)
    if not match:
        return None # if doesn't match, returns none, else:

    logger.info('Door activity detected:') #displays that
    

    # defines and formats the date and time
    tz = pytz.timezone(str(timezone))
    try:
        date = tz.localize(datetime(datetime.now().year,
                                    int(match.group('month')),
                                    int(match.group('day')),
                                    int(match.group('hour')),
                                    int(match.group('minute')),
                                    int(match.group('second'))))
    except ValueError:
        logger.warn('Invalid date: %s-%s-%s %s:%s:%s, event skipped'
                    % (datetime.now().year, match.group('month'),
                        match.group('day'), match.group('hour'),
                        match.group('minute'), match.group('second')))
        return None
    

    # extracts the name of sensor which the signal comes from (name split in 3 parts: sensor1:sensor2:sensor3)
    sensor = '%s%s%s' % (match.group('sensor1'), # ("Hello my name is %s" %"laure") displays (Hello my name is laure)
                         match.group('sensor2'), # match.group: %s%s%s matches sensor1:sensor2:sensor3 (from pattern)
                         match.group('sensor3'))


    # displays the event with a sentence
    logger.info("%s: The door sensor %s sent %s"
                % (date.isoformat(),
                    sensor, match.group('value'))) 


    #returns event with following info
    return {'type': 'event',
            'sensor': sensor,
            'sensorKind': 'door', 
            'value': match.group('value'), #match.group('value') is the signal value corresponding to the part "value" in the pattern
            'date': date.isoformat()} 


''' for example, returns:
{   'type':'event'
    'sensor':'sensor1:sensor2:sensor3'
    'sensorKind':'door'
    'value': 'ON'
    'date': wednesday 3 june 2015 17:48 } '''

```