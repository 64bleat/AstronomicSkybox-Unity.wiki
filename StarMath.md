# `static class StarMath`

## Description
A set of astronomy-related math methods.

## Uses
Used to calculate the positions of celestial objects. Transforms in the scene use **Horizontal coordinates**!

## Methods
Method | Description
-|-
static Quaternion **HorizontalFromEcliptic**(float eclipticLat(deg), float eclipticLong(deg), float latitude(deg), float longitude(deg), DateTime ut(UTC)) | Converts ecliptic coordinates to horizontal coordinates
static Quaternion **HorizontalFromEquatorial**(float declination(deg), float rightAscention(deg), float latitude(deg), float longitude(deg), DateTime ut(UTC)) | converts equatorial coordinates to horizontal coordinates
static Quaternion **Ecliptic2Equatorial**(DateTime ut(UTC)) | returns a quaternion that will convert an ecliptic quaternion to an equatorial quaternion.
static Quaternion **Equatorial2Horizontal**(float latitude(dec), float longitude(dec), DateTime ut(UTC)) | returns a quaternion that will convert an equatorial quaternion to a horizontal quaternion;
static double **Dmod**(double n, double m) | modulo for doubles
static double **JulianDays**(DateTime ut(UTC)) | convert a DateTime to julian days
static double **JulianDays2000Epoch**(double julianDays) | returns the julian day relative to the 2000 epoch
static double **LocalHourAngle**(double julianDays2000Epoch, double longitude(deg)) | returns the local hour angle at the given position and time
static double **ObliquityOfEcliptic**(double JulianDays2000Epoch) | returns the obliquity of the ecliptic plane at the given time;
static Quaternion **SolarPosition**(DateTime ut(UTC), float latitude(dec), float longitude(dec)) | returns a quaternion representing the horizontal coordinates of the sun
static Quaternion **LunarPosition**(DateTime ut(UTC), float latitude(dec), float longitude(dec)) | returns a quaternion representing the horizontal coordinates of the moon