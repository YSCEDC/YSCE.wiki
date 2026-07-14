# YSFlight Community Edition Physics Documentation

## Introduction

This document contains the physics model of the game and describes how different parameters are calculated. YSFCE runs on SI units, but will accept DAT file inputs in Imperial Units and convert them into SI units.

<br>

# YSFlight Atmospheric Model

The YSCE atmosphere extends from ground level (0 meters) to to 32,000 meters.

## Air Density

Air density in YSCE largely follows the [1976 U.S. Standard Atmosphere model](https://www.ngdc.noaa.gov/stp/space-weather/online-publications/miscellaneous/us-standard-atmosphere-1976/us-standard-atmosphere_st76-1562_noaa.pdf) below 16,000 meters, but deviates at higher altitudes due to the way performance is calculated in YSFlight legacy functions.

![YSCE Atmospheric Density](/YSCEDC/YSCE/blob/master/Documentation/Images/ysce_atmospheric_density_20250322.png)

Air density is interpolated from the following table using one-dimensional linear interpolation. For all altitudes outside this table, the nearest altitude's value is used.

| Altitude (m) | Air Density ($kg/m^3$) |
| ------------ | ------ | 
| 0 | 1.224991 | 
| 4000 | 0.819122 |
| 8000 | 0.529999 | 
| 12000 | 0.299988 | 
| 16000 | 0.153000 | 
| 20000 | 0.084991 |
| 31999 | 0.084991 | 
| 32000 | 0 | 

<br>


## Indicated Air Speed

Indicated air speed is calculated by the following formula:

$$IAS = TAS \times \sqrt\frac{\rho_{alt}}{\rho_{sea}}$$

Where:
- $IAS$ is the Indicated Air Speed (same units as TAS input)
- $TAS$ is the True Air Speed (regardless of units)
- $\rho_{alt}$ is the [Air Density](#Air-Density) at the aircraft's current altitude
- $\rho_{sea}$ is the [Air Density](#Air-Density) at Ground Level (altitude = 0 meters).



<br>

## Gravity

Gravity is treated as a constant throughout the YSFCE atmosphere:

$$g = 9.807$$

<br>

## Mach Number

The mach number of the aircraft is calculated by first determining the speed of sound at the aircraft's altitude and then dividing the aircraft's speed by that value:

$$Mach   =   \frac{TAS}{a}$$

Where:
- $TAS$ is the aircraft's True Air Speed in meters per second
- $a$ is the speed of sound at the aircraft's altitude in meters per second per the below table.


Interpolate the table below to find the speed of sound at a given altitude. For any altitude outside of this table, use the closest altitude's value.

| Altitude | Speed (m/s) |
|----------|----------|
| 0 | 340.294 |
| 4000 | 324.579 | 
| 8000 | 308.063 | 
| 12000 | 295.069 |

NOTE: This table is accurate for YSFlight 2018 and older and initial YSCE releases.

<br>




# Aircraft Engines & Thrust

## Thrust Vectoring

Thrust vectoring is calculated using the following equation for each of the 3 coordinates.

$$TV_a = TRSTDIR0_a * \left(1 - \frac{staThrustVector}{99}\right) + TRSTDIR1_a * \left(\frac{staThrustVector}{99}\right)$$

Where:
- $a$ indicates the x, y, or z coordinate portion of the thrust vectors 
- $TRSTDIR0$ is the [TRSTDIR0 DAT Variable](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#trstdir0)
- $TRSTDIR1$ is the [TRSTDIR1 DAT Variable](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#trstdir1)

 Note that in any calculation, the output vector gets normalized so that this doesn't magnify thrust calculations, only the direction.

 $$Magnitude = \sqrt{{TV_x}^2 + {TV_y}^2 + {TV_z}^2}$$

Therefore the normalized vector components can be calculated with:

$$\hat{TV_a} = \frac{TV_a}{Magnitude}$$

Where:
- $TV_a$ is a thrust vector component in the x, y, or z axis directions (aircraft body relative)
- $\hat{TV_a}$ is the normalized thrust vector component in the x, y, or z axis directions (aircraft body relative)

<br>

## Jet Engine Performance

Jet engine performance is a function of DAT variables and altitude. 

<br>

### Jet Engine Thrust

The thrust of the jet engine is calculated based on the DAT file, throttle setting and altitude (in the form of the jet engine thrust efficiency). This equation does not account for thrust reversers or thrust vectoring.

For non-afterburning operations:

$$T = \eta   \times   Thr   \times   THRMILIT$$

For afterburning operations: 

$$T = \eta   \times  \left[ THRMILIT   +   (THRAFTBN   -   THRMILIT)   \times   Thr \right]$$

Where:
- $T$ is the thrust force magnitude
- $\eta$ is the [Jet Engine Thrust Efficiency](#Jet-Engine-Thrust-Efficiency)
- $Thr$ is the throttle (0 to 1, where 0 = idle, 1 = max)
- $THRMILIT$ is the [DAT Variable THRMILIT](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thrmilit)
- $THRAFTBN$ is the [DAT Variable THRAFTBN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thraftbn)
<br>

The YSFlight and YSCE the minimum throttle possible with afterburner engaged is 60%. Therefore the minimum afterburner thrust can be simplified to this equation. Note that this often leaves a gap between the maximum non-afterburning thust and the minimum afterburning thrust.

$$T_{MinAB} = \eta \times  \left( 0.4 * THRMILIT + 0.6 * THRAFTBN  \right)$$

Where
- $T_{MinAB}$ is the thrust force at minimum afterburner throttle setting
- $\eta$ is the [Jet Engine Thrust Efficiency](#Jet-Engine-Thrust-Efficiency)
- $THRMILIT$ is the [DAT Variable THRMILIT](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thrmilit)
- $THRAFTBN$ is the [DAT Variable THRAFTBN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thraftbn)

### Jet Engine Thrust Efficiency

The Jet Engine Thrust Effiency $\eta$ is a function of altitude. For all altitudes between 0 and 32000m, $\eta$ is a one-dimensional linear interpolation of the table. For all values outside the table, the value of the closest is used.

| Altitude (m) | $\eta$ |
| ------------ | ------ | 
| -2000 | 1 | 
|4000 | 1|
| 12000 | 0.6 | 
| 16000 | 0.3 | 
| 20000 | 0.084991 | 
| 31999 | 0.084991 | 
| 32000 | 0 | 

![YSCE Jet Engine Thrust Efficiency](/YSCEDC/YSCE/blob/master/Documentation/Images/ysce_jet_engine_efficiency.png)


### Jet Engine Fuel Consumption

The DAT file defines the sea-level fuel consumption at maximum afterburning and non-afterburning throttle settings. 
<br>

#### YSFlight Fuel Consumption

For Afterburning operations:

$$\dot{F} = dt   \times   FUELABRN$$

For non-Afterburning operations:

$$\dot{F} = dt   \times   FUELMILI   \times   Thr$$

Where:
- $\dot{F}$ is the change in fuel weight
- $dt$ is the length of the time step in seconds
- $FUELABRN$ is the [DAT Variable FUELABRN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#fuelabrn)
- $FUELMILI$ is the [DAT Variable FUELMILI](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#fuelmili)

<br>

#### Future YSFCE Fuel Consumption

This future scheme allows for a closer approximation of Thrust Specific Fuel Consumption.

For Afterburning Operations:

$$\dot{F} = dt   \times   FUELABRN   \times   \left( \frac{T}{THRAFTBN} \right)$$

For Non-Afterburning Operations:

$$\dot{F} = dt   \times   FUELMILI   \times   Thr \times   \left( \frac{T}{THRMILIT} \right)$$

Where:
- $\dot{F}$ is the change in fuel weight
- $dt$ is the change in time
- $Thr$ is the throttle setting (0 to 1, where 0 = idle, 1 = max)
- $T$ is the thrust being generated by the engine
- $THRMILIT$ is the [DAT Variable THRMILIT](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thrmilit)
- $THRAFTBN$ is the [DAT Variable THRAFTBN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#thraftbn)

<br>

## Simple Propeller Engine Performance

The propeller thrust calculation involves air speed for slow and high-speed calculations. Propeller engines use the following DAT files.

<br>

### Slow Speed Thrust

When airspeed is below the PROPVMIN DAT variable setting there is a different equation for calculating how much thrust the engine produces.

$$P = PROPELLR   \times   Thr   \times   \frac{PROPEFCY}{PROPVMIN}$$ 

<br>

$$T = \frac{\rho_{alt}}{\rho_{sea}}   \times   \frac{P}{V}$$

where:
- $P$ is the engines effective power output
- $T$ is the thrust force generated by the propeller engine
- $\rho_{alt}$ is the [Air Density](#Air-Density) at the aircraft's current altitude
- $\rho_{sea}$ is the [Air Density](#Air-Density) at Ground Level (altitude = 0 meters)
- $V$ = Aircraft True Air Speed Velocity (m/s) in the thrust direction.
- $Thr$ = Throttle setting (0 to 1, where 0 = idle, 1 = max)
- $PROPELLR$ is the [DAT Variable PROPELLR](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propellr)
- $PROPEFCY$ is the [DAT Variable PROPEFCY](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propefcy)
- $PROPVMIN$ is the [DAT Variable PROPVMIN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propvmin)

<br>

### High Speed Thrust

When airspeed is equal to or above the PROPVMIN DAT variable setting the following thrust equations apply:

Upon loading the aircraft the following property is calculated:

$$PropK = - \left(\frac{PROPELLR   \times   PROPEFCY}{PROPVMIN^2}\right)$$

Which is used in calcualting the thrust of the aircraft

$$T_{Static} = PROPELLR   \times   \frac{PROPEFCY}{PROPVMIN}$$

<br>

$$T_{Max} = T_{Static} - PropK \times \left(PROPVMIN  \times  V \right)$$ 

<br>

$$T = T_{Max} \times Throttle \times \frac{\rho_{alt}}{\rho_{sea}}$$

Where:
- $T_{Static}$ Static thrust of propeller engine
- $T_{Max}$ Maximum thrust of the engine
- $V$ = Aircraft True Air Speed Velocity (m/s)
- $PropK$ = Unknown constant, probably a flux with J/s [^1]
- $\rho_{alt}$ is the [Air Density](#Air-Density) at the aircraft's current altitude
- $\rho_{sea}$ is the [Air Density](#Air-Density) at Ground Level (altitude = 0 meters)
- $PROPELLR$ is the [DAT Variable PROPELLR](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propellr)
- $PROPEFCY$ is the [DAT Variable PROPEFCY](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propefcy)
- $PROPVMIN$ is the [DAT Variable PROPVMIN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#propvmin)

[^1]: Need to understand what this is approximating in real world

<br>


## Real Propeller Thrust

In 2015 YSFlight, Soji introduced the real propeller engine model which also unlocked the ability to have multiple propeller engines.

Due to a number of complications with the modeling of this engine type, it is being depreciated and is not recomended for YSCE addons.

### Blades
Each engine defines performance for a single blade, and then multiplies that by the number of propellers in the engine. It is assumed that all blades are identical.











<br>



# Lift & Drag Coefficient Calculation

The Lift and Drag Coefficient calculations are performed when the DAT File goes through the auto-calculate process.

## Lift Coeficient Calculation

In YSCE, the Lift Cofficient is a function of a number of DATVARs and the Lift Coefficient curve as a function of angle of attack. The magnitude of the Lift Coefficient, is primarily calculated at two reference conditions: Cruise and Landing. The following constants are calculated when the DAT file is read and processed by YSCE:

$$C_{L_0} = \frac{g \times \left(WEIGHCLN + WEIGFUEL\right)}{0.5 \times \rho_{REFACRUS} \times REFVCRUS^2 \times WINGAREA}$$

<br>

$$C_{L_{Land}} = \left(\frac{ g  \times  \left(WEIGHCLN + WEIGFUEL \right)}{0.5 \times  \rho_{sea} \times V^2 \times WINGAREA} \right)   \left(\frac{1}{ 1.0 + CLBYFLAP }\right)   \left(\frac{1}{ 1.0 + CLVARGEO }\right)$$

<br>

$$C_{L_{Slope}} = \frac{C_{L_{Land}} - C_{L_0}}{REFAOALD}$$

where:
- $\rho_{REFACRUS}$ = Air Density at cruise altitude ([REFACRUS](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refacrus))
- $g$ = Gravitational Acceleration
- $\rho_{sea}$ is the [Air Density](#Air-Density) at Ground Level (altitude = 0 meters)
- $C_{L_0}$ = Lift coefficient at zero angle of attack.
- $C_{L_{Land}}$ = Lift coefficient at landing approach angle of attack
- $WEIGHCLN$ is the [DAT Variable WEIGHCLN](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#weighcln)
- $WEIGFUEL$ is the [DAT Variable WEIGFUEL](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#weigfuel)
- $REFACRUS$ is the [DAT Variable REFACRUS](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refacrus)
- $WINGAREA$ is the [DAT Variable WINGAREA](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#wingarea)
- $CLBYFLAP$ is the [DAT Variable CLBYFLAP](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#clbyflap)
- $CLVARGEO$ is the [DAT Variable CLVARGEO](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#clvargeo)


<br>

### Lift Coefficient For Helicopters

Note: For helicopters, $C_{L_0}$ and $C_{L_{Slope}}$ are zero.

<br>

### Lift Coefficient Regions

here are several regions to the Lift Coefficient curve which are defined by the DAT Variable values. The YSCE Lift Coefficient "curve" is defined by 6 reference angles of attack:

* A = [CRITAOAM](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoam) - [FLATCLR2](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#flatclr2) - [CLDECAY2](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#cldecay2)
* B = [CRITAOAM](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoam) - [FLATCLR2](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#flatclr2)
* C = [CRITAOAM](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoam)
* D = [CRITAOAP](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoap)
* E = [CRITAOAP](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoap) + [FLATCLR1](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#flatclr1)
* F = [CRITAOAP](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#critaoap) + [FLATCLR1](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#flatclr1) + [CLDECAY1](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#cldecay1)

![YSCE Lift Coefficient Curve](/YSCEDC/YSCE/blob/master/Documentation/Images/CL_Curves_definition_points.png)


These 6 angles form 5 regions of particular interest with different lift coefficient calculations.

- Negative AoA Decay (between A and B)
- Negative AoA Flat (between B and C)
- Between CRITAOAM and CRITAOAP (between C and D)
- Positive AoA Flay (between D and E)
- Positive AoA Decay (between E and F)



When $\alpha$ is in the Negative AoA Decay region:

$$\tau = 1.0 - \left(\frac{\left(CRITAOAM - FLATCLR2\right) - \alpha}{CLDECAY2}\right)$$

<br>

$$C_{L_{min}} = \left(C_{L_{0}} + CRITAOAM \times C_{L_{slope}}\right) \times \left(1.0 + CLBYFLAP \times staFlap \right)$$

<br>

$$C_L = C_{L_{min}} \times \tau$$

<br>

When $\alpha$ is in the Negative AoA Flat region:

$$C_L = \left( C_{L_{0}} + CRITAOAM \times C_{L_{slope}} \right) \times \left(1.0 + CLBYFLAP \times staFlap \right)$$

<br>

When $\alpha$ is between CRITAOAM and CRITAOAP:

$$C_L = \left(C_{L_{0}} + \alpha \times C_{L_{slope}}  \right) \times \left( 1 + staFlap \times CLBYFLAP   \right)$$

<br>

When $\alpha$ is in the Positive AoA Flat region:

$$C_L = \left(C_{L_{0}}  + CRITAOAP \times C_{L_{slope}} \right) \times \left(1.0 + CLBYFLAP \times staFlap \right)$$

<br>


When $\alpha$ is in the Positive AoA Decay region:

$$\tau = 1.0 - \left(\frac{\alpha - \left(CRITAOAP + FLATCLR1 \right)}{CLDECAY1}\right)$$

<br>

$$maxCl=(C_{L_{0}} + CRITAOAP \times C_{L_{slope}}) \times \left(1.0 + CLBYFLAP \times staFlap \right)$$

<br>

$$C_L = C_{L_{max}} \times \tau$$


<br>


### Lift Coefficient for Variable Geometry Wings

When an aircraft has Variable Geometry Wings, the following modification is applied to the lift coefficient calculated in earlier sections:

$$C_L = C_L \times \left(1.0 + CLVARGEO \times staVgw \right)$$

Where:
- $C_L$ is the lift coefficient
- $CLVARGEO$ is the [DAT Variable CLVARGEO](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#clvargeo)
- $staVgw$ is the aircraft's current [variable geometry value](#Variable-Geometry)

<br>

## Drag Coefficient Calculation 

The Drag coefficient is calculated in real time and has some approximations made to simplify the equations in the back end.

### Fixed-Wing Aircraft Drag Coefficient Fundementals

The drag coefficient has a lot of different considerations that need to be calculated before drag coefficients can be calculated.
- $T_{Cruise}$ = Thrust at [REFTCRUS](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#reftcrus), [REFVCRUS](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refvcrus), and [REFACRUS](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refacrus) conditions.
- $T_{V_{MAX}}$ = Thrust at REFACRUS, and [MAXSPEED](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#maxspeed) and a throttle setting of 1.0 or Max AB.
- $T_{Landing}$ = Thrust at [REFVLAND](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refvland) throttle setting, sea level and at REFVLAND speed without afterburner.

$$C_{D_{0}} = \frac{T_{Cruise}}{0.5 \times  \rho_{REFACRUS} \times REFVCRUS^2 \times WINGAREA}$$

<br>

$$C_{D_{Land}} = \left(\frac{T_{Landing}}{\left( 0.5 \times  \rho_{Sea} \times  REFVLAND^2 \times  WINGAREA \right)}\right)   \left(\frac{1}{ 1.0 + CDBYFLAP }\right)   \left(\frac{1}{ 1.0 + CDVARGEO }\right)   \left(\frac{1}{ 1.0 + CDBYGEAR }\right)$$

<br>

$$C_{D_{Const}} = \frac{C_{D_{Land}}   -   C_{D_{0}}}{REFAOALD^2}$$

<br>

$$C_{D_{MAX}} = \frac{T_{V_{MAX}}}{0.5  \times \rho_{REVACRUS} \times  MAXSPEED^2  \times WINGAREA}$$


<br>

### Helicopter Drag Coefficient Fundementals

Need to calculate properties for the propeller engine. YSFlight assumes that at zero air speed, the propeller thrust will be equal to:

$$T = g \times WEIGHCLN + WEIGLOAD + WEIGFUEL$$

We start calculating propeller 

$$PropK = - \left(\frac{PROPELLR   \times   PROPEFCY}{PROPVMIN^2}\right)$$

Then we can begin to calculate the reference thrust data
- $T_{Ref}$ = Thrust at $Thr_{Ref}$, REFVCRUS, and REFACRUS conditions.

$$Thr_{Ref} = MAXSPEED \times\sin\left(\frac{\pi}{18}\right)$$
<br>

$$T = T_{ref}  \times \sin \left( \frac{\pi}{18}  \right)$$

From these reference properties, we can calculate the drag conditions

$$C_{D_{0}} = \frac{T}{0.5  \times \rho_{REVACRUS}  \times  MAXSPEED^2  \times WINGAREA}$$

<br>

$$C_{D_{0_{MAX}}} = C_{D_{0}}$$

<br>

$$C_{D_{Const}} = 0$$

<br>

### Drag Coefficient Catches
In order to prevent the aircraft accelerating the faster it goes, YSCE does a simple check. If $C_{D_{0_{MAX}}} < C_{D_{0}}$, then:

$$C_{D_{0_{MAX}}} = C_{D_{0}}$$

### Drag Coefficient Buildup

When calculating drag, the angle of attack is artificially bounded to the range defined below:

$$(-1 \times MAXCDAOA) \le \alpha \le MAXCDAOA$$

<br>

Afterwards, the drag coefficient is built up as different influences are accounted for.

#### Initial Cd Calculation


The initial drag coefficient is calculated as such:

$${C_D}_1 = C_{D_{0}} + C_{D_{Const}} \times \alpha^2$$

<br>

#### Critical Speed Drag Coefficient Buildup

If the aircraft is faster than CRITSPED, or if $C_{D_{MAX}}$ is less than $C_{D_{0}}$ and CRITSPED is slower than MAXSPEED, the the following additional contributions are calculated:

$${C_D}_2 = {C_D}_1 + \left(C_{D_{MAX}} - C_{D_{0}} \right) \times \frac{V - CRITSPED}{MAXSPEED - CRITSPED}$$

<br>

Otherwise:

$${C_D}_2 = {C_D}_1$$
 
<br>

#### Effector Drag Coefficient Buildup

NOTE: If the aircraft doesn't have CDSPOILR defined, then it defaults to zero. If the aircraft doesn't have CDVARGEO defined, it defaults to zero.

$${C_D} = {C_D}_2 \times \left(1.0 + CDSPOILR \times staSpoiler\right) \times \left(1.0 + CDVARGEO \times staVgw\right) \times \left(1.0 + CDBYFLAP \times staFlap\right) \times \left(1.0 + CDBYGEAR \times staGear\right)$$

#### Invalid Results
In some cases it is possible to create physically impossible results like negative drag. If $C_D < 0$, then:

$$C_D = C_{D_{MAX}}$$


<br>

# Tire Friction

When on-ground the [TIREFRIC](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#tirefric) DAT variable defines a dynamic friction coefficient that will slow down the aircraft. 

$$F_{tire} = F_{Normal} * TIREFRIC$$

Where the normal force is simply the weight of the aircraft, minus any aerodynamic lift, and accounts for any slope the aircraft is on.


<br>


# Brakes

All aircraft (fixed-wing and helicopter) have brakes to slow them down when on the ground.

## Braking Force

The brake force is calculated by:

$$F_B = B   \times  C_B$$

Where:
- $F_B$ is the braking force
- $B$ is the amount of brakes applied
- $C_B$ is the braking constant.

### Braking Constant Calculation

Helicopters have a different braking constant than fixed-wing aircraft:

$$C_{B_{Helo}} = \frac{\left( WEIGHCLN   +   WEIGFUEL \right) \times V^2}{2  \times  REFLNRWY}$$

Where:
- $V$ = 30 m/s

For fixed wing aircraft the [REFVLAND](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#refvland)  value is used instead of 30 m/s.

$$C_{B_{Wing}} = \frac{\left( WEIGHCLN   +   WEIGFUEL \right)  \times REFVLAND^2}{2   \times   REFLNRWY}$$


<br>

# Variable Geometry

The variable geometry wing position is controlled by [VGWSPED1](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#vgwsped1) and [VGWSPED2](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables#vgwsped2).

- When the aircraft's speed is below VGWSPED1, then the VGW value is 1, or fully swept forward. 
- When the aircraft's speed is above VGWSPED2, then the VGW value is 0, or fully swept back.
- When the aircraft's speed is between VGWSPED1 and VGWSPED2, then the following equation is used:

$$staVGW = 1 - \frac{V - VGWSPED1}{VGWSPED2 - VGWSPED1}$$



<br>



# Radar Cross Section

The Radar Cross Section (RCS) of an aircraft defines several charactaristics relating to targetting and weapons, primarily the range at which enemey aircraft and ground objects can achieve a weapons lock and thus successfully fire a guided weapon.

Thanks to Ultraviolet for investigating this functionality in [YSFlight](https://forum.ysfhq.com/viewtopic.php?f=307&t=10851).

## Calculating Aircraft Radar Cross Section

The radar cross section of an aircraft is controlled by the aircraft's [DAT File](/YSCEDC/YSCE/wiki/Aircraft-DAT-File-Variables) and weapon loadout.

When all loaded weapons are on HRDPOINTs defined as "INTERNAL", then the RCS is calculated as such:

$$RCS = RADARCRS + BMBAYRCS \times (staBombBayDoor + staGear)$$

Where:
* $RADARCRS$ is the DAT variable RADARCRS
* $BMBAYRCS$ is the DAT variable BMBAYRCS
* staBombBayDoor is the decimial percentage that the weapon bay doors (if equiped) are open (0=closed / 1=Open)
* staGear is the decimal percentage that the landing gear are down (0 = Up / 1 = Down)

When there are weapons loaded on HRDPOINTs without the INTERNAL designation:

$$RCS = 1$$

Note that Flare Pods and External Fuel tanks are never counted as weapons for this calculation. Additionally, AIM9 and AGM65 weapons do not count. When there are 38 or fewer rockets loaded, they count as weapons for the RCS calculation, however if more than 38 rockets are loaded, then they no longer count for the RCS calculation.


## RCS Impact on YSCE Navigation Radar

In YSCE, each server can set a configuration parameter to specify the Minimum Radar Altitude (MRA) which defines the altitude below which aircraft will not appear on the in-game radar. for aircraft with an RCS value lower than 1.0, the Effective Minimum Radar Altitude (eMRA) increases proportinal to the decrease in RCS value.

$$eMRA = MRA + 1000 * (1 - RADARCRS + BMBAYRCS \times (staBombBayDoor + staGear))$$

Where:
- eMRA is the Effective Minimum Radar Altitude (meters)
- MRA is the Server-defined Minimum Radar Altitude (meters)
* $RADARCRS$ is the DAT variable RADARCRS
* $BMBAYRCS$ is the DAT variable BMBAYRCS
- staBombBayDoor is the decimial percentage that the weapon bay doors (if equiped) are open (0=closed / 1=Open)
- staGear is the decimal percentage that the landing gear are down (0 = Up / 1 = Down)

## RCS Impact on YSCE HUD Target Circle

YSCE will overlay a circle around another aircraft flying when the aircraft. Above the eMRA, the range at which this circle will appear is reduced to 1000m regardless of the circle range setting or target aircraft RCS.


## Getting Shot At

### Getting Shot At By SAMs

The lateral range of the first shot of a Surface to Air Missile (SAM) is directly proportinal to to the absolute value of the target aircraft's RCS value, up to a maximum RCS value of 1.25, afterwhich a further increase in RCS will not increase the SAM's targeting range. At an RCS value of 0.00, SAMs will not engage at any range.

$$SAM First Shot Range = SAMRANGE \times min \left( 1.25 , abs\left( RCS \right) \right)$$

Where:
- SAMRANGE is the value defined for SAMRANGE in the SAM's DAT File
- RCS is the instantaneous RCS value calculated above.

### Getting Shot at By AAA

In YSCE, Anti-Aircraft Artillery (AAA) ground objects have two modes: AAA Mode and Turret Mode. 

When in AAA Mode, the lateral range of the first shot by AAA is unaffected by RCS and will shoot whenever the target aircraft is within the range defined as GUNRANGE in the DAT file.

When in Turret Mode, the lateral range of the first shot by AAA follows the same behavior as SAMs


### Air to Air Missiles

In YSCE there are three states of missile lock: Red Lock, Yellow Lock, and Subwindow Lock. All are affected by RCS. The Red and Yellow locks are affected by the theoretical maximum range of a weapon type being used by the targeting aircraft, while the Subwindow has a theoretical infinite range.

The Subwindow Lock range is:

$$LockRange = WPNRANGE \times abs\left( RCS \right)$$

The Yellow Lock range is:

$$LockRange = min \left( WPNRANGE \times 0.8, WPNRANGE \times abs\left( RCS \right) \right)$$

The Red Lock range is:

$$LockRange = min \left( WPNRANGE \times 0.5, WPNRANGE \times abs\left( RCS \right) \right)$$


There are some special differences with regards to AIM120 weapons below eMRA. For more information, see the weapons pages for more details.





<br>

# DAT Variables

The following table of DAT variables are used during the performance model calculations for YSFCE.

| DAT Variable | Data | Definition | Unit Type |
| ------------ | ---| ---------- | --------------- |
| WEIGHCLN | float | Weight of aircraft without fuel or cargo/weapons | Weight |
| WEIGFUEL | float | Maximum weight of fuel that can be loaded | Weight |
| PROPELLR | float | Power of the engine | Power |
| PROPVMIN | float | Speed where T = P/V becomes valid. Defaults to 30m/s if not supplied. | Speed |
| PROPEFCY | float | The efficiency factor of the propeller. Defaults to 0.7 if not supplied | None | 
| AFTBURNR | Boolean | Indicates if the aircraft has an afterburning engine. Automatically set to FALSE if propeller DAT Variables are in the DAT file. | N/A |
| THRAFTBN | float | The maximum afterburning thrust output of the engine at sea level | Weight |
| THRMILIT | float | The maximum non-afterburning thrust output of the engine at sea level | Weight |
| FUELABRN | float | Amount of fuel burned per second at maximum afterburning thrust setting at sea level | Weight |
| FUELMILI | float | Amount of fuel burned per second at maximum non-afterburning thrust setting at sea level | Weight |
| WINGAREA | float | Wing Area | Area | 
| CLVARGEO | float | $C_L$ Effect due to variable geometry wing | N/A |
| CDVARGEO | float | $C_D$ effect due to variable geometry wing | N/A |
| CLBYFLAP | float | $C_L$ Effect due to flaps | N/A |
| CDBYFLAP | float | $C_D$ effect due to flaps | N/A |
| CDBYGEAR | float | $C_D$ effect due to landing gear | N/A |
| CRITAOAP | float | Positive critical angle of attack | Angle |
| CRITAOAM | float | Negative critical angle of attack | Angle |
| MAXSPEED | float | Maximum Speed | Speed |
| REFVCRUS | float | Cruise Speed | Speed |
| REFACRUS | float | Cruise Altitude | Length |
| REFTCRUS | float | Cruise throttle setting | N/A |
| REFVCRUS | float | Cruise Speed | Speed |
| REFAOALD | float | Landing approach angle of attack | Angle |
| REFTHRLD | float | Throttle setting at landing | N/A |
| REFVLAND | float | Landing Speed | Speed |
| REFLNRWY | float | Runway distance required to stop | Length |
| TRSTDIR0 | vector | Vector of the thrust direction when thrust vector is set to full aft | Length |
| TRSTDIR1 | vector | Vector of the thrust direction when thrust vector is set to full down | Length |


