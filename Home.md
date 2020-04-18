Welcome to the AIRPORT_ALIAS_CREATION wiki!

The following will take you through easy guided steps to create all alias commands associated with an airport.
For questions about syntax, utilize this page for reference: https://rc.zlcartcc.com/tiki-index.php?page=Command_References

When done with an airport, go back through the new alias file and check for errors.

This system is build with the assumption that all procedures for an airport will be completed without closing the BATCH File.

This BATCH File does not take into account two or more airports using the same procedure (SID/STAR). For those instances, it is suggested that the user use this BATCH File to make both airports and then go manually edit the output per your facility methods for this situation.

Example:
KBIL and 6S8 both use the BOI DP. As a result, ZLC would use the following as a response to the .TCRAFTBIL command:

This DP serves KBIL and 6S8 airport. Type the RWY assignment after the command for KBIL such as
{.CRAFTBIL28L}. For 6S8 airport, type {.TCRAFTBIL6S8}.



Create these publications in the order listed below.

Complete all of one type of publication prior to moving onto another.

Example: Complete all IAPs before making any DPs.


1)   APD (airport diagrams)

2)   IAP (Instrument Approach Procedures)
     -Note: Not including HI-IAPs

3)   DP (Departure Procedures - ODP/SID)

4)   STAR (Standard Terminal Arrival Route)