Here's a list of known issues:

##Timestamps
Although HP's CEF documentation is quite explicit around formatting of the messages timestamp formatting is very fluid  For example, `rt`, `start` and `end`) are specified as:

> "The time at which the event related to the activity was received. The format is MMM dd yyyy HH:mm:ss or milliseconds since epoch (Jan 1st 1970)." 

Yet, many vendors use different formats (e.g. FireEye includes TimeZone information).

As consequence, `rt`, `start` and `end` keys support the following formats specified in `Appendix A`:

> 1. Milliseconds since January 1, 1970 (integer)
> 2. MMM dd HH:mm:ss.SSS zzz
> 3. MMM dd HH:mm:ss.SSS
> 4. MMM dd HH:mm:ss zzz
> 5. MMM dd HH:mm:ss
> 6. MMM dd yyyy HH:mm:ss.SSS zzz
> 7. MMM dd yyyy HH:mm:ss.SSS
> 8. MMM dd yyyy HH:mm:ss zzz
> 9. MMM dd yyyy HH:mm:ss

The other timestamp keys (e.g. `deviceCustomDate1`) are treated as Strings.


_Note: We are currently waiting for HPE to provide clarification around this and will adjust code accordingly._