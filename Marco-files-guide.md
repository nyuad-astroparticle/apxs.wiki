# Macro commands available in apxs simulation

## Atmosphere changes

```
/apxs/atmo <atmosphereName> <pressure>
```

### Available atmospheres:
- Mars
- Air
- Vacuum
- CO2

### Pressure details
Pressure values should be in `mbar`. The pressure of Mars and Vacuum can not be altered, therefore any pressure can be put when selecting those. We recommend 0 for clarity. 

The pressure values are only supported as a decimal or integer. Scientific format is not supported.

## Disk sources

### Creating sources
```
/apxs/createMultipleSources <Number>
```

This macro creates a Number of disk sources of predefined geometry and distance from the detector. Their material is set to G4_Fe by default which can be changed later. Their physical volume names are set to `DiskPV_i` where `i` is the index between 0 and Number.

Example of 4 sources added. (insert an image of 4 sources)

### Setting the material
```
/apxs/sourceMaterialAndName <Material> <SourceName>
```

This macro set the material of a disk sources provided. Example use:

```
/apxs/sourceMaterialAndName G4_Cd DiskPV_2
```

### Choosing the active source
```
/apxs/activeVolume <Disk Volume>
```

Selects with of the disks is irradiating at the moment. Each disk is simulated independently from others, rather than in parallel. 

## Target

```
/apxs/targetMaterial <Material> 
```
Sets the target material to any default Geant4 material. 

```
/apxs/tiltAngle <xAngle> <zAngle> 
```
Rotates the target plane around X and Z axes. Angles should be provided in degrees. 







