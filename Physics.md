YSFlight Community Edition (YSCE) retains much of YSFlight's physics engine, however there are some tweaks which clean up some bugs and issues in particular situations.

# Atmosphere

The YSCE atmosphere extends from ground level (0 meters) to 32,000 meters. 

## Air Density
The YSCE Atmospheric Density largely follows the Standard Atmospheric Model below 16,000 meters, but deviates at higher altitudes due to the way performance is calculated.

![YSCE Atmospheric Density](/YSCEDC/YSCE/blob/master/Documentation/Images/ysce_atmospheric_density_20250322.png)


# Gravity

YSCE gravity is a constant value at all altitudes:  

$$g = 9.807  m/s^2$$

# Indicated Air Speed
An aircraft's Indicated airspeed is a function of its altitude and True Air Speed. 

$$IAS = TAS \times \sqrt\frac{\rho_{alt}}{\rho_{sea}}$$

Where:
* $IAS$ is the Indicated Airspeed
* $TAS$ is the True Airspeed
* $\rho_{alt}$ is the [Air Density](#air-density) at the aircraft's altitude.
* $\rho_{sea}$ is the [Air Density](#air-density) at sea level (0 meters altitude).



# Jet Engines

The Jet Engine performance calculations are relatively straight forward and a function of DATVARs and Altitude.

## Jet Engine Thrust

The thrust of the jet engine is calculated based on the DAT file, throttle setting and altitude (in the form of the jet engine thrust efficiency). This equation does not account for thrust reversers or thrust vectoring.

For non-afterburning operations:

$$T = \eta   \times   Thr   \times   THRMILIT$$

For afterburning operations: 

$$T = \eta   \times   THRMILIT   \times   (THRAFTBN   -   THRMILIT)   \times   Thr$$

Where:
- $\eta$ is the [Jet Engine Thrust Efficiency](#Jet-Engine-Thrust-Efficiency)
- $Thr$ is the throttle (0 to 1, where 0 = idle, 1 = max)
<br>

## Jet Engine Thrust Efficiency

The Jet Engine Thrust Effiency $\eta$ is a function of altitude. For all altitudes between 0 and 32000m, $\eta$ is a one-dimensional linear interpolation of the table. For all values outside the table, the value of the closest is used.

| Altitude (m) | $\eta$ |
| ------------ | ------ | 
| 0 | 1 | 
| 4000 | 1|
| 12000 | 0.6 | 
| 16000 | 0.3 | 
| 20000 | 0.084991 | 
| 31999 | 0.084991 | 
| 32000 | 0 | 

![YSCE Jet Engine Thrust Efficiency](/YSCEDC/YSCE/blob/master/Documentation/Images/ysce_jet_engine_efficiency.png)


## Jet Engine Fuel Consumption

The DAT file defines the sea-level fuel consumption at maximum afterburning and non-afterburning throttle settings. YSCE does not account for altitude in fuel consumption rates.

For Afterburning operations:

$$\dot{F} = dt   \times   FUELABRN$$

For non-Afterburning operations:

$$\dot{F} = dt   \times   FUELMILI   \times   Thr$$

Where:
- $\dot{F}$ is the change in fuel weight
- $dt$ is the change in time
- $Thr$ is the throttle setting

<br>


# Lift Coefficient

In YSCE, the Lift Cofficient is a function of a number of DATVARs and the Lift Coefficient curve as a function of angle of attack, is primarily calculated at two reference conditions: Cruise and Landing. The YSCE Lift Coefficient "curve" is defined by 6 reference angles of attack:
* A = CRITAOAM - FLATCLR2 - CLDECAY2
* B = CRITAOAM - FLATCLR2
* C = CRITAOAM
* D = CRITAOAP
* E = CRITAOAP + FLATCLR1
* F = CRITAOAP + FLATCLR1 + CLDECAY1

![YSCE Lift Coefficient Curve](/YSCEDC/YSCE/blob/master/Documentation/Images/CL_Curves_definition_points.png)