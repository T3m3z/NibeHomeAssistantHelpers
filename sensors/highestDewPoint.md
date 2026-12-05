# Highest Dew Point
Calculates highest dew point from a list of sensors that have label "Dew Point Check". Create that label and add that to sensors (you can add only temperature sensors, code expects that humidity sensor can be found by replacing "temperature" with "humidity).

**Device Class:** Temperature  
**State Class:** Measurement  
**Unit of Measurement:** °C

```Jinja
{% set sensors = label_entities('dew_point_check') | select('match', 'sensor.') | list %}
{% set ns = namespace(dewpoint=-100) %}
{% for sensor in sensors %}
  {% set t_name = sensor | replace("humidity", "temperature") %}
  {% set h_name = sensor | replace("temperature", "humidity") %}
  {% if has_value(t_name) and has_value(h_name) %}
    {% set t = states(t_name) | float(none) %}
    {% set h = states(h_name) | float(none) %}
    {% set k2 = 17.62 %}
    {% set k3 = 243.12 %}
    {% set lnrh = log(0.01 * h) %}
    {% set q1 = (k2 * t) / (k3 + t) %}
    {% set q2 = (k2 * k3) / (k3 + t) %}
    {% set dewpoint = (k3 * ((q1 + lnrh) / (q2 - lnrh))) | round(1) %}
    {% if dewpoint > ns.dewpoint %}
      {% set ns.dewpoint = dewpoint%}  
    {% endif %}
  {% endif %}
{% endfor %}
{{ ns.dewpoint | default("unavailable") }}
```
