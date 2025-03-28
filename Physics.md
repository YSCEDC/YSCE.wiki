YSFlight Community Edition (YSCE) retains much of YSFlight's physics engine, however there are some tweaks which clean up some bugs and issues in particular situations.

# Atmosphere

The YSCE atmosphere extends from ground level (0 meters) to 32,000 meters. 

## Air Density
The YSCE Atmospheric Density largely follows the Standard Atmospheric Model below 16,000 meters, but deviates at higher altitudes due to the way performance is calculated.

![YSCE Atmospheric Density](/YSCEDC/YSCE/blob/master/Documentation/Images/ysce_atmospheric_density_20250322.png)


# Gravity

YSCE gravity is a constant value at all altitudes.  $$g = 9.807  m/s^2$$

# Indicated Air Speed
An aircraft's Indicated airspeed is a function of its altitude and True Air Speed. 

$$IAS = TAS \times \sqrt\frac{\rho_{alt}}{1.225}$$

Where
* $$IAS$$ is the Indicated Airspeed
* $$TAS$$ is the True Airspeed
* $$\rho_{alt}$$ is the [Air Density](#air-density) at the aircraft's altitude.
