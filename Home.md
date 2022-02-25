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

An instance of the `FortuneHyperbolicImplementation` class can be used to calculate a Voronoi diagram by calling the `calculate()` method.

### Drawing Diagrams

We provide the `VoronoiCanvas` class from [canvas.hpp](canvas.hpp) to draw a calculated diagram into an `.svg` file. The class `VoronoiCanvasOptions` is used to specify the drawing options. Use it, e.g., as follows

```c++
VoronoiCanvasOptions canvas_options;
canvas_options.width = 500;
canvas_options.height = 500;

VoronoiCanvas canvas(v, sites);
canvas.set_options(canvas_options);
canvas.draw_diagram("diagram.svg");
```
where `v` is a VoronoiDiagram and `sites` are a vector of `Point<double>` as above.

Alternatively, the `canvas.write_delaunay_triangulation("output_file.txt")` can be used to generate a text file with the Delaunay triangulation of the sites in which each line consists of two integers a and b denoting that the a-th and b-th site from the input are connected (a and b refer to the index of the sites in the passed vector).

The struct `VoronoiCanvasOptions` offers the following adjustable attributes
```c++
struct VoronoiCanvasOptions {
        double width = 300, height = 300;
        double line_width = 0.01, point_width = 0.02;
        double resolution = 0.01;
        string voronoi_edge_color = "black";
        string delaunay_edge_color = "red";
        string point_color = "black";
        string background_color = "white";
        bool draw_delaunay = true;
    };
```
with:
* `width`: the width of the output image in pixels
* `height`: the width of the output image in pixels
* `line_width`: controls thickness of the drawn edges
* `point_width`: controls size of the drawn points
* `resolution`: controls the step size in which hyperbolic lines (Voronoi edges) are drawn. Smaller values result in more fine-grained drawing and larger image size.
* `voronoi_edge_color`: color of the Voronoi edges 
* `delaunay_edge_color`: color of the edges of the Delaunay triangulation (drawn as straight lines)
* `point_color`: color of the sites
* `background_color`: color of the background
* `draw_delaunay`: whether to draw the lines of the Delaunay triangulation or not