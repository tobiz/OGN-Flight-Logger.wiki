# Welcome to the OGN-Flight-Logger wiki!
# Objectives
The objectives of the OGN Flight Looger are:

1. To automatically record take off and landing times, flight duration and maximum height attained
1. To provide these results on a daily basis in a database table and in a .csv format file
1. To only operate during the hours of daylight at a specified location
1. To be parametrizable for airfield location, airfield name, minumum speed considered as stationary, minimum duration considered to be a flight, name of file to hold SQLite database, name of file holding internal database schema, interval for sending Keep Alives to the data source socket, URL of Flarmnet database, URL of APRS server and port number

# Development issues
The first development issue was that the python libfap library module caused an error when called (note this has been reported by others).  The solution was found in the data structures returned by the corresponding C library and the python code.  Once this was identified the solution was simple.  The author of libfap.py has been notified. I decided to include the corrected libfap.py directly in OGN Flight Logger until the libfap.py author issues a fix.

# Future developments
The first major development before the first release will be to remove redundant code and comments, to include logging using a standard Python logging module.  Any major issues/bugs identified in the beta release will be resolved; there may be some minor bugs but these will be addressed as and when required in incremental beta and final releases.

The future direction of development is to present the OGN Flight Logger output as a web page.
Also a potential development is a battery powered logger for remote flight line operations. This would run on a battery powered Raspberry PI with a co-linear array aerial, wifi and web server. This would then give remote access via tablet or smart phone to the active flight log; this is probably a long term objective although most necessary sub-systems have been identified.

# Current Status
The current status is that the first Beta version has been released as an Eclipse PyDev project.  However, installing the Python code together with the dependent libraries etc. should give an operational system; this version is undergoing additional live operational testing.

