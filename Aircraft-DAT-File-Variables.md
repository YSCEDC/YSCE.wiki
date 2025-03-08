# DAT Files & DAT Variables

YSFlight Community Edition (YSCE), like YSFlight, uses a data file (.dat) that defines the performance and handling characteristics of an aircraft along with available weaponry and predefined viewpoints for the player. Specific information is assigned to DAT Variables (DATVARs) which is interpreted by YSCE. Many DATVARs are required in a DAT File, otherwise YSCE cannot properly understand the aircraft's properties. Other DATVARs are optional as YSCE will use default values if absolutely necessary for performance calculations.

This page will introduce new YSCE Users and Modders to the specifics of the DATVARs and how they need to be defined in the DAT file, however this page does not go into depth on how the performance and handling DATVARs are used by YSCE calculations.

##  What Is A DAT Variable?
A DAT Variable (DATVAR) is an eight-character alpha-numeric code (some exceptions) that defines a particular aspect of YSCE Aircraft. Depending on the DATVAR different inputs, of the correct data type and [units](https://github.com/YSCEDC/YSCE/wiki/Units-(Measurement)) are required to fully define the DATVAR. YSCE retains the legacy YSFlight DATVARs, even if no longer in use in order to maintain backwards compatibility with many older YSFlight Addons.



# DAT VARs By Category

This page organizes DATVARs into different categories based broadly speaking what the DATVAR is used for. 

## Administrative DATVARs

These DATVARs are used by YSCE in order to manage and sort aircraft and define basic expectations for performance and purpose.

### IDENTIFY

The IDENTIFY DATVAR is a required for all Aircraft DAT files and provides the name of the aircraft as it should be displayed to the user in menus and in-game HUD circle overlays. This is YSCE's unique identifier for an aircraft, so when defining this variable, it should be completely unique. YSCE only recognizes the first 32 characters in the IDENTIFY string. If there are multiple aircraft where the IDENTIFY string is identical in the first 32 characters, YSCE will load the same aircraft with the same name it first encountered in all the air*.lst files combined.

While not required, it is highly Recommended to encapsulate the IDENTIFY string in quotation marks as shown in the examples below:

| DAT Line Examples for IDENTIFY | 
| ----- | 
| IDENTFIY "F-16C_FIGHTING_FALCON" |
| IDENTIFY "(HQP)A-4G_[RAAN/NO.805]" |

A common practice to ensure a unique IDENTIFY string, even for common aircraft type/model/series and/or airline, is to use a unique Tag at the beginning to indicate the author or pack of origin. This serves a dual purpose as it makes searching for addons from a particular author or pack much easier.

### SUBSTNAM

The SUBSTNAM DATVAR is a recommended Aircraft DATVAR, and is highly Recommended for optimal user experience. This DATVAR is only used in server-play as a way for the addon author to define the IDENTIFY name of an alternate Aircraft to render in place of this Aircraft for any user that does not have this Aircraft installed. The name provided must be an exact match to another aircraft's IDENTIFY name. 

| DAT Line Examples for SUBSTNAM | 
| ----- | 
| SUBSTNAM "F-18C_HORNET" |

Because most YSCE users do not un-install the default aircraft that come with YSCE, these are the most common choices for use in the SUBSTNAM line as most users will have something representative of the missing aircraft to look at. Since YSCE does not have all possible aircraft types that might need a default replacement for the SUBSTNAM, most modders will choose something of similar size or type as the Aircraft they are creating. For example, since there is no default F-35 in YSCE, a modder releasing an F-35 aircraft might select the stock F-22 as a replacement since it is a stealth fighter aircraft, or perhaps the stock F-16 since it is a single-engine multi-role fighter aircraft.


### CATEGORY

The CATEGORY DATVAR is a required Aircraft DATVAR. The CATEGORY is used for two primary purposes: 
- Filtering or limiting aircraft of similar types to appear in search results or simulations
- Defining general autopilot performance

The table below shows all of the available CATEGORY values and some of the common ways YSFlight and YSCE modders assign the CATEGORY options.

| CATEGORY | Typical uses|
| --- | --- |
| NORMAL | Most transport and cargo aircraft, whether civilian or military |
| FIGHTER | Jet or rocket powered Fighter and Fighter-Bomber aircraft |
| UTILITY | Helicopters | 
| ATTACKER | Subsonic Attack aircraft | 
| AEROBATIC | Airshow aircraft that don't fit into one of the above CATEGORY options | 
| HEAVYBOMBER | Jet-powered dedicated bomber aircraft |
| TRAINER | Jet-powered trainer aircraft that should be more stable |
| WW2FIGHTER | Propeller-powered small combat aircraft |
| WW2ATTACKER | Propeller-powered attack or small bomber aircraft | 
| WW2BOMBER | Larger multi-engine propeller bombers | 
| WW2DIVEBOMBER | Rarely used outside of propeller-powered dive bombers |


### AIRCLASS

The AIRCLASS DATVAR is not a required Aircraft DATVAR for airplanes, but is required for Helicopters. YSCE uses the Helicopter AIRCLASS to calculate certain ground and thrust characteristics unique to helicopters.

| DAT Line Examples for AIRCLASS | 
| ----- | 
| SUBSTNAM AIRPLANE |
| SUBSTNAM HELICOPTER |



## Engine DATVARs

This section covers the DATVARs common between Jet and Propeller engines. The two engine models mostly use different DATVARs. YSCE only supports a single engine type for an aircraft and so only one set of DATVARs should appear in a DAT file.


### FUELMILI

The FUELMILI DATVAR is a required DATVAR for all aircraft. This defines the maximum fuel consumption (weight per second) when the jet engine is operating at 100% throttle without afterburner. For propeller aircraft this defines the maixmum fuel consumption (weight per second) when the propeller engine is operating at 100% throttle.


| DAT Line Examples for FUELMILI | 
| -- | 
| FUELMILI 5.0kg  |
| FUELMILI 2lb |


### THRSTREV

The THRSTREV is optional for all aircraft. This defines the percentage of the engine's thrust that can be reversed, as a decimal percent (0 to 1 representing 0 to 100%), when the reverse thrust command is engaged. YSCE will accept all numeric values but will bound the interpreted input to between 0 and 1. If this DATVAR is not included in the DAT File, there will be no reverse thrust for the aircraft.

| DAT Line Example for THRSTREV | 
| -- | 
| THRSTREV 0.1  |


## Jet Engine DATVARs

### AFTBURNR

The AFTBURNR DATVAR is a required Aircraft DATVAR for aircraft with jet engines. When set to TRUE, it permits after-burning jet engine operation. When set to FALSE it keeps jet engines to non-after-burning operation. The general practice is to leave this set to FALSE for propeller aircraft.

### THRAFTBN

The THRAFTBN DATVAR is a required DATVAR for aircraft with after-burning jet engines (AFTBURNR TRUE). This defines the maximum thrust of the Jet Engine when operating at 100% Afterburner at sea level.

| DAT Line Examples for THRAFTBN | 
| -- | 
| THRAFTBN 30.0t |
| THRAFTBN 5000lb |


### THRMILIT

The THRMILIT DATVAR is a required DATVAR for aircraft with jet engines. This defines the maximum thrust of the Jet Engine when operating at 100% thrust without afterburner at sea level.

| DAT Line Examples for THRMILIT | 
| -- | 
| THRMILIT 15.0t  |
| THRMILIT 2000lb |


### FUELABRN

The FUELABRN DATVAR is a required DATVAR for aircraft with after-burning jet engines. This defines the fuel consumption (weight per second) when the jet engine is operating the afterburner. The fuel flow does not change with throttle, only when the afterburner is engaged.

| DAT Line Examples for FUELABRN | 
| -- | 
| FUELABRN 9.0kg  |
| FUELABRN 10lb |



## Propeller DATVARs

While YSFlight has the REALPROP propeller engine model, this is being depreciated in YSCE. The basic (legacy YSFlight) Propeller engine model is the only one allowed for YSCE and uses the DATVARs in this section.

### PROPEFCY

The PROPEFCY DATVAR is optional for propeller aircraft and should be excluded from DAT Files for jet engine aircraft. This variable defines the overall efficiency of the propeller as a decimal percent (0 to 1 representing 0 to 100%). If not defined in the DAT file, YSCE will use a default value of 0.7, or 70% efficient. 

| DAT Line Example for PROPEFCY | 
| -- | 
| PROPEFCY 0.825  |



### PROPELLR

The PROPEFCY DATVAR is required for propeller aircraft and should be excluded from DAT Files for jet engine aircraft. This variable defines the rated power of a propeller engine. If an aircraft has multiple propeller engine, this variable should be the sum of all the engines rated powers.

| DAT Line Example for PROPELLR | 
| -- | 
| PROPELLR 15000.0HP  |
| PROPELLR 5000 J/s  |



### PROPVMIN

The PROPVMIN DATVAR is optional for propeller aircraft and should be excluded from DAT Files for jet engine aircraft. This defines the speed at which will change the method for calculating propeller thrust. Below this speed, YSCE will use a static thrust model. Above this speed YSCE will account for the airspeed of the aircraft and how that influences thrust. If not defined, YSCE will assume a default 30 meters per second.



## Cockpit DATVARs

This section covers the DATVARs that control cockpit views, HUD, Alerts, and Instrument Panel. 






# Aircraft DATVAR Compendium

This table provides a summary of the YSCE Aircraft DATVARs and their expected data types and default [units](https://github.com/YSCEDC/YSCE/wiki/Units-(Measurement)).

| DAT Variable | Data Type | Definition / Purpose | Unit Type | Required? | Category | 
| ------------ | ---| ---------- | --------------- | --------------- | ---- |
|IDENTIFY | String | The name of the aircraft as it should be displayed in YSCE | N/A | Yes | Admin | 
| SUBSTANM | String | The name of the aircraft that should be rendered in place of this aircraft if the user does not have it installed. | N/A | Recommended | Admin | 
| CATEGORY | String | Provides basic sorting and similar performance matching for simulations and Autopilot performance buckets | N/A | Yes | Admin | 
| AIRCLASS | String | Unlocks helicopter-unique performance and handling. | N/A | Yes (Helicopters) | Admin | 
| FUELMILI | float | The fuel consumption (weight per second) of a propeller or jet engine when operating at 100% throttle without afterburner.  | Weight | Yes | Engine | 
| THRSTREV | float | The percentage of the engine's thrust that can be produced in reverse | N/A | No | Engine | 
| AFTBURNR | Boolean | Indication if the aircraft has an after-burning jet engine | N/A | Yes (Afterburner) | Engine | 
| THRAFTBN | float | The maximum thrust of a jet engine when the afterburner is engaged at 100% throttle at sea level. Requires AFTBURNR TRUE. | Weight | Yes  (Afterburner) | Engine |
| THRMILIT | float | The maximum thrust of a jet engine when operation 100% throttle without the afterburner engaged at seal level. | Weight | Yes (Jets) | Engine | 
| FUELABRN | float | The fuel consumption (weight per second) of a jet engine when operating with the afterburner engaged at any throttle setting | Weight | Yes (Afterburner) | Engine | 
| PROPEFCY | float | The percent efficiency (decimal) of a propeller engine's propeller | N/A | Recommended  (Propeller) | Engine | 
| PROPELLR | float | The power of a propeller engine | Power | Yes (Propellers) | Engine | 
| PROPVMIN | float | The speed above which static propeller thrust calculation is disabled | Speed | Recommended (Propeller) | Engine | 
