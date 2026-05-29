# Layout override file

An optional configuration file that allows you to modify conky settings at runtime:
- The alignment of a conky
- Excluding a conky in the set from running

### Alignment
```
                             optional field
                               /
format: configFilename:x:y:alignment
    ex. cpu:18:510:top_right
        memory:100:200
```
The `alignment` property is optional and can be ommitted.

### Exclusions
To exclude conkys in the set from being launched, use the `ignore` directive.
```
format: ignore:<configFilename>
    ex. ignore:usbDevices
```
### Comments
Comments (`#`) are supported, they have to be on their own line.

## Sample layout override file
```
# portrait
# all conkys on the left side
sidebar:0:350
sidebarMemoryGraph:15:854
sidebarTemperature:15:-238:mr

# exclude
ignore:applications
```