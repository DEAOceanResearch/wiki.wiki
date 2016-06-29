# Positional accuracy

How close is close enough? At the equator 1 degree of latitude is 60 miles or 110.57 km. 1 second is 30.72 meters. FAA data suggests position obtained by GPS can be within 3.35 m with 95% confidence. 3.35 m is ~1/10 of a second. Reporting position to 1/10 of a second is then sufficient to record position obtained by the most accurate method we have. 1 degree is 36000 tenths of a second. 1/36000 is 0.00002778 of a degree. So reporting latitude and longitude in degrees to 5 decimal places is sufficient to record position with as much precision as our instruments can measure it. 1 minute is 600 tenths of a second. 1/600 is 0.001667 of a minute. Reporting latitude and longitude in degrees and decimal minutes requires 3 decimal places in minutes to record position as precisely as we can measure it. 

A more rigorous way of determining that this is the right number of decimals to report position is to look at the effect of the 3.35 m error in the GPS position, i.e., [position] &plusmn; 3.35 m. 

| Recording as: | Representation | With Error |
| --- | ---: | ---: |
| Degrees, minutes, seconds | 12<sup> o</sup> 34 ' 56.7 " |  12<sup> o</sup> 34 ' 56.7 &plusmn; 0.1 " |
| Degrees and decimal minutes | 12<sup> o</sup> 34.945 ' |  12 <sup>o</sup> 34.945 &plusmn; 0.002 ' |
| Decimal degrees | 12.58242<sup> o</sup> | 12.58242 &plusmn; 0.00003 <sup>o</sup> |

Note that this is true for any Latitude. However the distance between lines of Longitude varies, depending on the Latitude you are at. 


