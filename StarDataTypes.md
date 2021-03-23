# `struct StarData`

## Description
Represents the properties of a star necessary for visual representation.

## Use
Used internally during a StarGenerator's star generation process.

## Fields
Field | Description
-|-
int **hip** | Hipparcos catalog ID
float **ra**(deg) | Right-Ascension
float **dec**(deg) | Declination
float **dist**(parsec) | Distance
float **mag** | Apparent visual magnitude
float **ci** | Color index (blue magnitude - visual magnitude)
float **lum** | Luminosity (a multiple of solar luminosity)

# `struct ConstellationData`

## Description
Represents the properties necessary for mapping a constellation to its associated stars using their HIP IDs.

## Use
Used internally during a StarGenerator's constellation generation process.

## Fields
Field | Description
-|-
string **name** | constellation name
List<List<int>> hipLines | constellation lines mapped to the HIP IDs of stars