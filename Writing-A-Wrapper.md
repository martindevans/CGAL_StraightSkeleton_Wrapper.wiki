This is a brief guide on how to write another wrapper function for CGAL.

## 1. Expose your datastructures

The native CGAL datastructures are heavily based on templating and so they're totally opaque to C#. For my implementation of Straight Skeletons I wrote [Poly](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L29), [PolyArray](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L35) and [SkeletonHandle](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L41).