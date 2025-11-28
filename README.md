# Altherma 4 Home Assistant

The *Daikin Altherma 4* heat pump has a Modbus TCP interface.
This is a configuration for Home Assistant's [*Modbus* integration](https://www.home-assistant.io/integrations/modbus).
- `modbus.yml` configures all available registers.
- `template.yml` configures a [template number](https://www.home-assistant.io/integrations/template#number) which sets the power limit register.

##  Usage

Include the files in `configuration.yml` or copy the content.
```
modbus: !include modbus.yml
template: !include template.yml
```
It makes sense to remove entities that are not available or interesting in your scenario.

## Integration

The question is, does it make sense to create a custom_component? :thinking:
