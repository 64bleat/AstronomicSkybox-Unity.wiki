# **StarGenerator** : Monobehaviour
## Description
Generates a set of **star meshes** from a table of star data to be used inside a **skybox**.
## Use
Attach this component to your skybox GameObject. set `starDataPath` to point to link to `StellarData.txt`.
Adjust the other fields to your liking and click the **Generate** button. Save the generated meshes as
a prefab or keep them internal within the scene.
## Fields
Field|Description
-|-
string **starDataPath ** |  Path to a star data file in a Resources folder.