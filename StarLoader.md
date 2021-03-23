# `static class StarLoader`

## Description
Static methods for loading StarData and ConstellationData from text tables to useable data arrays.

## Use
Used internally by StarGenerator to convert text tables into useable data arrays.

## Methods
Method | Description
-|-
static StarData[] **LoadStarData**(string path) | Loads a resource at `path` into a StarData[].
static ConstellationData[] **LoadConstellationData**(string path) | Loads a resource at `path` into a ConstellationData[].