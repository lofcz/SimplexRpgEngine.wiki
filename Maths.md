<p align="center">
  <img src="http://stagl.cz/imageHosting/simplex/maths.png"/>
</p>

Maths component in Simplex serves a simple purpose - to provide a large library of number related functions, dealing with vectors, interpolations, trigonometry, time, matrices and other. Due to SGML being a strongly typed language, types are a very important topic when speaking about numbers. A different amount of memory is needed to hold different types of numbers, depending on whether the number is whole and how long it is. `float`, `double` and `decimal` types have fractional part. Not all types are listed below, just the most significant ones:

Type | Range | Used for
--- | --- | ---
`bool` | true & false | Logical switch
`byte` | -256 to 256 | <0..1> is often mapped to <0..256>
`short (int16)` | -32,768 to 32,767 | Generally not used in Simplex
`int (int32)` | -2,147,483,648 to 2,147,483,647 | Used where whole numbers are expected most often
`long (int64)` | -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 | Generally not used in Simplex
`float (single)` | ±1.5 x 10<sup>−45</sup> to ±3.4 x 10<sup>38</sup> | Used for vector operations
`double` | ±5.0 × 10<sup>−324</sup> to ±1.7 × 10<sup>308</sup> | Standard for most of math operations
`decimal` | ±1.0 x 10<sup>–28</sup> k ±7.9228 x 10<sup>28</sup> | Generally not used in Simplex

# Sections
- [Number functions](https://github.com/lofcz/SimplexRpgEngine/wiki/number-functions)
- [Interpolations](https://github.com/lofcz/SimplexRpgEngine/wiki/interpolations)
- [Vectors](https://github.com/lofcz/SimplexRpgEngine/wiki/vectors)
- [Matrices](https://github.com/lofcz/SimplexRpgEngine/wiki/matrices)
- [Date & time](https://github.com/lofcz/SimplexRpgEngine/wiki/Date-Time)


Back to [Manual](https://github.com/lofcz/SimplexRpgEngine/wiki/Manual)