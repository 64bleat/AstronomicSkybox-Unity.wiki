# `class TimeManager : MonoBehaviour`

## Description
A singleton component that manages a scene's date and time.

## Use
Attach this component to a persistent GameObject within the scene.

## Fields
Field| Description
-|-
string **startTime** | `DateTime.TryParse(startTime)` is called on `Awake()` to initialize scene time
bool **startAtRealTime** | check this to initialize scene time to your current computer time
float **initialtimeScale**| timeScale is initialized to this on `Awake()`
static DateTime **currentTime** | current scene time
static float **timeScale** | current time scale

## Methods
Method|Description
-|-
static void **SetCurrentTime**(DateTime t) | set `currentTime` to t;