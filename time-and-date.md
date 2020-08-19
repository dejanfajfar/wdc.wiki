# Date and Time formats

## Time format

**wdc** uses a simplified time format similar to the military (_hhmm_). This uses a 24 hour format, so not AM/PM.

The table below should provide some additional information and clarification on how this time format maps to the more standard 24 and 12 hour format

| hhmm | 24 Hour | 12 hour |
|---|---|---|
|0000|00:00|12:00 AM
|0100|01:00|01:00 AM
|0200|02:00|02:00 AM
|0300|03:00|03:00 AM
|0400|04:00|04:00 AM
|0500|05:00|05:00 AM
|0600|06:00|06:00 AM
|0700|07:00|07:00 AM
|0800|08:00|08:00 AM
|0900|09:00|09:00 AM
|1000|10:00|10:00 AM
|1100|11:00|11:00 AM
|1200|12:00|12:00 PM
|1300|13:00|01:00 PM
|1400|14:00|02:00 PM
|1500|15:00|03:00 PM
|1600|16:00|04:00 PM
|1700|17:00|05:00 PM
|1800|18:00|06:00 PM
|1900|19:00|07:00 PM
|2000|20:00|08:00 PM
|2100|21:00|09:00 PM
|2200|22:00|10:00 PM
|2300|23:00|11:00 PM

The minutes work as _expected_.

## Date format

**wdc** uses the standard _ISO8601_ date format (```YYYY-MM-DD```).

***sample***

2020-10-25 -> 25th october 2020