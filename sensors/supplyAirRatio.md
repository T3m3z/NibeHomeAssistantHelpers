# Fresh coil "Ratio"
Calculates the ratio between supply air, supply water and outdoor temp. Might be usable for RN1 (valve used to change flow to supply air coil) or to detect clogged filter?

Requires that you enable BT2 and BT22 sensors/have data for them. Use an outdoor temperature sensor that is closest to the air that the device draws in.

State Class: Measurement
```Jinja
{% set t_outdoor = states('sensor.atc_a2bf_temperature') | float %}
{% set t_supply_water = states('sensor.bt2_supply_temp_s1_40008') | float %}
{% set t_supply_air = states('sensor.bt22_supply_air_temp_40075') | float %}

{{ ((t_supply_air - t_outdoor) / (t_supply_water - t_outdoor)) | round(3) }}
```
