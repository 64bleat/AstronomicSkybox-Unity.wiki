# `class **StarGenerator** : Monobehaviour`
## Description
Generates a set of **star meshes** from a table of star data to be used inside a **skybox**.

## Use
Attach this component to your skybox GameObject. set `starDataPath` to point to link to `StellarData.txt`.
Adjust the other fields to your liking and click the **Generate** button. Save the generated meshes as
a prefab or keep them internal within the scene.

## Fields
Field|Description
-|-
string **starDataPath** |  Path to a star data file in a Resources folder
string **constellationDataPath** | Path to a constellation map file in a Resources folder
Transform **starContainerPrefab** | generated star meshes will be parented to this Transform
MeshRenderer **starMeshTemplate** | MeshRenderer template for star meshes
Material **starMaterial** | Material used by star meshes
float **starDistance**(m) | Radius of star mesh sphere
float **starScale**(deg) | Size of star mesh quads
GameObject **constellationTemplate** | template prefab for constellations
LineRenderer **constellationLineTemplate** | template prefab for constellation lines

## Methods
Method|Description
-|-
void Generate() | Generates stars listed in the file at path `starDataPath`

