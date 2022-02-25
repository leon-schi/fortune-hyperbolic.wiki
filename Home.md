## Welcome to the fortune-hyperbolic wiki!

Here is some reference on how to use the library.

### How to run the algorithm

The algorithm is implemented in the `FortuneHyperbolicImplementation` class. You can instantiate it as follows

```c++
VoronoiDiagram v;
vector<Point<double>> sites = {{1, 2}, {3, 4}};
FortuneHyperbolicImplementation<Kernel<_float_T>, _float_T> fortune(v, sites);
```
where 
* `Kernel` is a class inheriting from the abstract `Kernel` class. Currently the only implementation avaliable is `FullNativeKernel` which does all computations in the polar coordinate model of hyperbolic space
* `_float_T` is the floating point type to use. You can use ordinary `double` or high precision floating point numbers from boost multiprecisiton like, e.g., `number<mpfr_float_backend<200, allocate_stack>>`. See [main.cpp](main.cpp) for an example.