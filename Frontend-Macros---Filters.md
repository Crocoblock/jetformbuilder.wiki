# Table of Contents

* [`ifEmpty`](#ifempty)
* [`length`](#length)
* [`T`](#t)
* [`toDate`](#todate)
* [`toDateTime`](#todatetime)
* [`toTime`](#totime)
* [`addMin`](#addmin)
* [`addHour`](#addhour)
* [`addDay`](#addday)
* [`addMonth`](#addmonth)
* [`addYear`](#addyear)
* [`subMin`](#submin)
* [`subHour`](#subhour)
* [`subDay`](#subday)
* [`subMonth`](#submonth)
* [`subYear`](#subyear)
* [`setMin`](#setmin)
* [`setHour`](#sethour)
* [`subDay`](#subday)
* [`setMonth`](#setmonth)
* [`setYear`](#setyear)

## ifEmpty
If the macro returns an empty value, the filter will return the value passed in the argument

### Arguments
Any argument, except for the parentheses `(` and `)`

### Example

Macro string:
```
Value from field is: %field_name|isEmpty(empty)%
```

Result if `field_name` is empty:
```
Value from field is: empty
```

Result if `field_name` is filled with value "123"
```
Value from field is: 123
```

## length
Returns the length of the string or array

### Example

Macro string:
```
Number of charatcers from field is: %field_name|length%
```

Result if `field_name` is filled with value "123"
```
Number of charatcers from field is: 3
```

## T
Returns the time stamp. Usually used in conjunction with Date & Datetime and Time Field.

### Example

For Date Field
```
%date_field|T%
```

Result if `date_field` is filled with value "2022-10-22"
```
1666386000000
```

For Datetime Field
```
%datetime_field|T%
```

Result if `datetime_field` is filled with value "2022-10-22T17:49"
```
1666450140000
```

For Time Field
```
%time_field|T%
```

Result if `time_field` is filled with value "17:49" and today is 2022-10-22. (Today's date is taken as a basis.)
```
1666018173371
```

## toDate
Gets a timestamp from the macro and formats it according to the Date field format

### Example
https://github.com/Crocoblock/jetformbuilder/wiki/Frontend-Macros---External-Macros#ctcurrentdate

## toDateTime
Gets a timestamp from the macro and formats it according to the Datetime field format

### Example
https://github.com/Crocoblock/jetformbuilder/wiki/Frontend-Macros---External-Macros#ctcurrentdate

## toTime
Gets a timestamp from the macro and formats it according to the Time field format

### Example
https://github.com/Crocoblock/jetformbuilder/wiki/Frontend-Macros---External-Macros#ctcurrentdate

## addMin
Adds minutes via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will add **1 minute**

## addHour 
Adds hours via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will add **1 hour**

## addDay
Adds days via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will add 1 day

## addMonth
Adds months via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will add 1 month

## addYear
Adds years via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will add 1 year

## subMin
Subtracts minutes via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will subtract 1 minute

## subHour
Subtracts hours via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will subtract 1 hour

## subDay
Subtracts days via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will subtract 1 day

## subMonth
Subtracts montha via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will subtract 1 month

## subYear
Subtracts years via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will subtract 1 year

## setMin
Sets a minute via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will set 0 minute

## setHour
Sets a hour via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will set 0 hour

## setDay
Sets a day via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will set 1 day

## setMonth
Sets a month via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will set 1 month

## setYear
Sets a year via an argument to a macro that returns a date or timestamp

### Arguments
Integer only. If no argument is passed, the filter will return the value without changes
