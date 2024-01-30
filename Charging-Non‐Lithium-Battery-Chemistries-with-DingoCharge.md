DingoCharge for Shizuku was written from the ground up to support only lithium-ion type chemistries, including variants like LiFePO4 and high-voltage Li-ion/LiHV. However, other rechargeable battery chemistries are common in the field, including lead-acid and nickel-metal hydride/nickel-cadmium. Each chemistry has different characteristics that make them less amenable to the constant-current/constant-voltage (CC/CV) charging scheme used for lithium-ion. However, DingoCharge is flexible enough to at least partially support charging these chemistries, with some tweaks to the default settings.

Formal support for lead and nickel chemistries is planned, but currently is not yet implemented. This page will be updated to reflect formal support if/when that is done.

# Charging Lead-Acid (PbA)

## Slow/Standby Charging
6-volt and 12-volt lead-acid batteries can be float-charged by setting the charge voltage to use 3.4 volts per "cell", and a 2S or 4S "cell count" respectively; this results in a charge voltage of 13.6 and 6.8 volts which is suitable for keeping lead-acid batteries fully charged in a standby configuration. Setting the termination rate to zero will disable the charge termination threshold and the default 24-hour timeout feature, turning DingoCharge into a float charger. Set the charge current to C/3 or less (with 1C corresponding to the amp-hour capacity of the battery), as long as it is within range of the adapter you are using to charge the battery; there is generally no harm in charging at a lower current.

## Fast/Cyclic/2- or 3-Stage Charging
Fast-charging lead-acid batteries in the traditional 3-stage manner (see [this article](https://www.power-sonic.com/blog/how-to-charge-a-lead-acid-battery/) from PowerSonic, under the "Lead Acid Battery Cycle Charging" section) can be approximated in two separate charge sessions. The bulk/constant-current and absorption/constant-voltage stages can be configured by using 3.65 (or 3.7) volts per "cell"; a 2S or 4S "cell count" for a 6-volt and 12-volt battery, respectively; and a termination rate of 0.01C. The charge current should be configured as described in the previous Slow/Standby Charging subsection, but more care should be taken to match the configured charge current and the (maximum) output of the USB-C PD adapter. The final float charge stage is ultimately optional, but if you want to float-charge the battery afterwards, you can configure DingoCharge for float charging as previously described (note that it may reject the configuration if you immediately set the charge profile, as it may take a bit of time before the battery's voltage naturally relaxes down to the point where a float charge can be applied).

# Charging Nickel-Metal Hydride and/or Nickel-Cadmium (Ni-MH/Ni-Cd)

There are two ways to charge nickel-type chemistries: fast and slow charging. Slow charging is easier to set up, is gentler on the battery, and requires no additional external hardware; this is the recommended way to charge a nickel-type chemistry battery. Fast charging requires an external temperature sensor like the LM35 or TMP36 attached to the D+ pin, with thermal protections enabled.

## Slow Charging

Set the charge current to C/10, and the charge voltage to close to (1.75V/cell x number of cells; under normal conditions, this voltage threshold should never be reached), and a termination rate of 0.99C. The default time limit of 24 hours is a bit longer than it should be, and needs to be changed to 16 hours in the ```Advanced...``` menu. When charging is complete, DingoCharge will enter a timeout fault, but this functions the same way as a normal charge termination internally.

## Fast Charging

Set the charge current to 1C, and the charge voltage as shown above in the Slow Charging section. Enable the ```Ext Temp Sensor``` feature in the ```Advanced...``` menu (ensure the settings match the sensor you are using), with an overtemperature threshold of 45 degrees C, and overtemperature recovery disabled. Be sure to attach the temperature sensor **directly** to the battery cell(s), as this is the primary method to determine whether charging is complete (this is a crude method of the delta-T charge termination scheme, relying on a fixed threshold rather than a rate of change). When charging is complete, the cells will begin to heat up; once the 45 degree threshold is reached, DingoCharge enters an overtemperature fault state, which internally functions the same way as a normal charge termination.

# Charging Sodium-Ion (Na-ion)

Sodium-ion batteries, while still new and uncommon (and untested in DingoCharge) as of 2024, share a lot of similarities with Li-ion batteries in terms of charging (i.e. they require a CC-CV charging scheme). Charging voltages can vary widely, but their per-cell voltages should already be within the range that DingoCharge natively supports; a cursory search online shows voltages from 3.7 to 4 volts per cell. Adjustments to the precharge voltage threshold may be required if the battery is deeply discharged. This can be done the ```Advanced...``` menu. Be sure to check the official specifications for the cell(s) you are using.