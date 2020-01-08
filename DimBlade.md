DimBlade is used to split a string of pixels into multiple blades which can have their own styles. It takes three arguments:

     DimBlade(percentage, blade_definition)

Note the use of () instead of <>, as DimBlade is a regular function, not a template. DimBlade will wrap a blade definition and reduce the brightness of the output. If percentage is 10.0, the blade will be 10% as bright, produce less heat and the battery will last longer. Note that some effects, like clash will NOT be dimmed, which can make it stand out more than normal.
