# Table of Contents
<details open>
<summary>Macros</summary>

* [`%CT::CurrentDate%`](#ctcurrentdate)
* [`%CT::Min_In_Sec%`](#ctmin_in_sec)
* [`%CT::Hour_In_Sec%`](#cthour_in_sec)
* [`%CT::Day_In_Sec%`](#ctday_in_sec)
* [`%CT::Month_In_Sec%`](#ctmonth_in_sec)
* [`%CT::Year_In_Sec%`](#ctyear_in_sec)

</details>
  
<details open>
<summary>Filters</summary>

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
</details>

# Macros

## `%CT::CurrentDate%`
Returns the timestamp. This is a replacement for [`Date.now()`](https://developer.mozilla.org/ru/docs/Web/JavaScript/Reference/Global_Objects/Date/now)

## `%CT::Min_In_Sec%`
Returns the number of milliseconds in one minute

## `%CT::Hour_In_Sec%`
Returns the number of milliseconds in one hour

## `%CT::Day_In_Sec%`
Returns the number of milliseconds in one day

## `%CT::Month_In_Sec%`
Returns the number of milliseconds in one month

## `%CT::Year_In_Sec%`
Returns the number of milliseconds in one year

# Filters

## ifEmpty
If the macro returns an empty value, the filter will return the value passed in the argument

### Arguments
Any argument, except for the parentheses `(` and `)`

## length
Returns the length of the string or array
  
## T
Returns the time stamp. Usually used in conjunction with Date & Datetime and Time Field.
For example

* for Date field with value `2022-10-22` it will return `1666386000000`
* for Datetime field with value `2022-10-22T17:49` it will return `1666450140000`
* for the Time field with value `17:49` it will return 1666018173371. This is today's date with a modified time.

## toDate
Gets a timestamp from the macro and formats it according to the Date field format

## toDateTime
Gets a timestamp from the macro and formats it according to the Datetime field format

## toTime
Gets a timestamp from the macro and formats it according to the Time field format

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
