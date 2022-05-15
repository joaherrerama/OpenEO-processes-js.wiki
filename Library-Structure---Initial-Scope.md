The Library is a prototype and seeks to evaluate a couple of processes:

### Common Functions
* Load: The function receives a URL o File and the function create the OERaster Object 
* Save Result: Recieves the EO raster Object and export an Image (Not sure)
*** 

### Math Statistics
* count:[specification](https://processes.openeo.org/#count)
* max: [specification](https://processes.openeo.org/#max)
* min: [specification](https://processes.openeo.org/#min)
* mean: [specification](https://processes.openeo.org/#mean)
* median:[specification](https://processes.openeo.org/#median)
* mode:[specification](https://processes.openeo.org/#mode)
* sd:[specification](https://processes.openeo.org/#sd)
* variance:[specification](https://processes.openeo.org/#variance)
***

## Vegetation Indices:

* NDVI: [especification](https://processes.openeo.org/#ndvi)
* Normalized Difference: [especification](https://processes.openeo.org/#normalized_difference)
***

### Extras
* Multiplication: two matrices are given and are multiplied if possible
* Division: two matrices are given and are divided if possible

### Maybe
* Display (WebGl integration)

### Classes 

### Band

```
export class OERasterBand{
    constructor(BufferArray, label) {
      this.BufferArray = BufferArray;
      this.label = label
    }
    valitadorOEBand(){
      return true
    }
}
```

#### Raster 

```
export default class OERaster{
  constructor(bands, source, exif) {
    this.bands = bands
    this.source = source
    this.exif = exif
  }
  valitadorOERaster(){
    return true
  }
}
```

#### Cubes (Experimental)

```
export class OERastercube {
  constructor(rasters) {
    this.rasters = (rastersArray) =>{
      try {
        validation = rastersArray[0].validatorOERaster()
        if(validation){
          return bands
        }
      } catch (error) {
        throw Error('The object is not an array or EORaster')
      }
    };
    this.dimensions = []
  }
}
```
