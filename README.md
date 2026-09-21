# Moment32

Moment is a format that describes a partially defined date or time, such as the time of a coming appointment in common speech.

For example:

> Tuesday at 4:15 pm

There is no year, month, day specified. All parts are optional in a Moment.


## Format details

The format fits in a 32 bit word with the following fields:

```
yyyyyyyyyMMMMdddddDDDhhhhhmmmmmm

y: year (9 bit)
M: month (4 bit)
d: day (5 bit)
D: day of week (3 bit)
h: hour (5 bit)
m: minute (6 bit)
```

The value 0 means the field is unset.


### Year field

The year can be short or long.

```
0: unset
1...100: short year 0 to 99
112...511: long year 1800 to 2199
```


### Month field

```
0: unset
1...12: month 1 to 12 of year
```


### Day field

```
0: unset
1...30: day 1 to 30 of month
31: last day of the month
```


### Day of week

```
0: unset
1...7: day 1 to 7 of week
```

As per ISO 8601 standard the week begins on Monday and ends on Sunday.


### Hour field

```
0: unset
1...25: hour 0 to 24
```

Note that the format does not distinguish between a 12-hour clock and a 24-hour clock.


### Minute field

```
0: unset
1...60: minute 0 to 59
```


## Examples

* Tuesday at 4:15 pm

```
0x00001450
```

Day of week = 2
: _day of week_, **Tuesday**
 
Hour = 17
: _hour_, **16**

Minute = 16
: _minute_, **15**

---

* 7:01

```
0x00000202
```

Hour = 8
: _hour_, **7**

Minute = 2
: _minute_, **1**

---

* Wednesday, June the eleventh, 2025

```
0xa8b2d800
```

Year = 337
: _long year_, **2025**

Month = 6
: _month of year_, **June**

Day = 11
: _day of month_, **11**

Day of week = 3
: _day of week_, **Wednesday**

---

* 23:59 on last day of 98

```
0x31e7c63c
```

Year = 99 
: _short year_, **98**

Month = 12
: _month of year_, **December**

Day = 31 
: _day of month_, **last**

Hour = 24 
: _hour_, **23**

Minute = 60
: _minute_, **59**
