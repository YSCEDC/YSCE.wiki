<b>Editor's Note:</b> This page is still in development. Information may not be complete. In the meanwhile, [Iceman's tutorial on YSFHQ](https://forum.ysfhq.com/viewtopic.php?f=33&t=801) may prove instructive.

***

# Instrument Panel Files

YSCE, like YSFlight, uses an external file to define an instrument pane and control which instruments are shown, their position, size, and specific customization for certain instruments. 


## General Formatting Notes
Instrument (*.ist) files are very similar to DAT Files in that they use 8-character alpha-numeric (and underscore) variable names to define the different types of panels and their properties. Additionally lines starting with REM are treated as whole-line comments are ignored. 

The specific formatting and customization of instruments in the instrument panel is discussed below, however the following general principals apply

### Round Instruments

Round instruments (e.g. airspeed indicator) are positioned by 3 variables in the following order:
1. Horizontal Coordinate
2. Vertical Coordinate
3. Instrument Radius

### Rectangular Instruments

Rectangular Instruments (e.g. Flap Position) are defined by 4 variables in the following order:
1. Upper Left Corner Horizontal Coordinate
2. Upper Left Corner Vertical Coordinate
3. Lower Right Corner Horizontal Coordinate
4. Lower Right Corner Vertical Coordinate