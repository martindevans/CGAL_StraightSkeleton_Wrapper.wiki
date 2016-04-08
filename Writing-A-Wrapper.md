This is a <strike>brief</strike> guide on how to write another wrapper function for CGAL.

## 1. Expose your datastructures

The native CGAL datastructures are heavily based on templating and so they're totally opaque to C#. For my implementation of Straight Skeletons I wrote [Poly](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L29), [PolyArray](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L35) and [SkeletonHandle](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L41). These can be divided into two different approaches to exposing data to C#...

#### Copy the Data
Poly and PolyArray simply contain the raw data necessary to calculate a straight skeleton. These structs are mirrored with exactly the same struct definitions in C#; [Poly](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L310), [PolyArray](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L288). Note the explicit sequential layout on these structs - this guarantees that the C# JIT does not reorder or even pad the fields, that struct will be exactly 8 bytes in memory and is thus guaranteed to line up with the same struct declared in C++. 

There's also an additional helper struct which only exists on the C# side, [Point2](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L295) - this is helpful because CGAL expects the data as a float array (alternating indices are X and Y), the explicit sequential layout guarantees I can simply cast a float* to a Point2* and get the data as I want. I imagine this approach would be useful anywhere CGAL expects vector data.

To use these structs I copy the data into them. That's done with [this method](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L247) which simply creates a C# array of the data. You can then see [here](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L152) I can take a pointer to the array (it must be fixed, to ensure that the garbage collector doesn't move the array around in memory and invalidate the pointer) and that eventually gets [cast into a float*](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L155) and passed into a Poly structure which will be passed onto CGAL later.

Once inside C++ these structs are not *directly* used by CGAL - they contain the right data but are not in the right format. You can see [here](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L51) the data gets taken out of the Poly struct and copied again into a CGAL struct Polygon_2.

This approach is pretty easy to code but has an obvious drawback - endless copying of the data simply to get it into a convenient form! The C# data can't be directly passed to C++ so it has to be converted into a Poly, and then *that* can't be directly passed to CGAL so it has to be converted into a CGAL::Polygon_2. This isn't so bad for simple 2D shapes passed into straight skeleton generation, but is likely to be a bad idea for complex 3D shapes with many more points. Another disadvantage of this approach is that the data is ultimately stored in a C# array (temporarily fixed in place, to stop the GC interfering) - the data cannot be used by CGAL after the fixed { } block ends.

#### Directly Manipulate CGAL

The [GenerateStraightSkeleton](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L67) method returns a void* to C#. This is stored in the C# StraightSkeleton class as an [IntPtr](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L12). When the class is disposed (ensure you implement the proper [Dispose/Finalize pattern](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L324) to prevent memory leaks) a [C++ method](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L151) is called which converts this opaque pointer back into the correct type and then deletes it.

The C# cannot do anything useful with this pointer (it points to a structure which contains a templated CGAL struct, something C# just fundamentally cannot interact with) but it *can* pass it back to C++. An example of this is the offset method - in CGAL this requires an already generated Straight Skeleton structure passed in (it contains intermediate data useful for calculating the offset) - on the [C# side](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L97) the opaque handle is passed in and then on the [C++ side](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L109) this is cast into the correct type and passed directly to CGAL.

This approach is significantly more complex to implement - there's unmanaged memory which needs to be properly disposed of and the void* is completely opaque to C# so *all* the work has to be done over on the C++ side. If the void* pointed to a more complex datastructure there would need to be a multitude of exported C++ methods to interact with it in all the different ways required. However it has the significant advantage that the data is only copied once (from C# form directly into CGAL form) and it allows multiple chained CGAL operations (e.g. GenerateStraightSkeleton -> GenerateOffset).

Nb. This example only shows data coming *back* from CGAL but it can be used to pass data in too:

    //C#
    void* opaquePointer = CppMethodWhichCreatesSomeCgalObject();
    CppMethodWhichManiupulatesThisPointer(opaquePointer, myData);
    CppMethodWhichDoesWhateverYouWantWithCgal(opaquePointer);

## 2. Write Wrappers

A wrapper method needs to be declared in C#:

    [DllImport("CGAL_StraightSkeleton_Wrapper", CallingConvention = CallingConvention.Cdecl)]
    private static extern unsafe PolyArray GenerateOffsetPolygon(void* outer, float distance);

For further details see the [MSDN P/Invoke guide](https://msdn.microsoft.com/en-us/library/aa288468(v=vs.71).aspx).

The implementation is then over on the C++ side:

    extern "C" __declspec(dllexport) PolyArray GenerateOffsetPolygon(void* opaqueHandle, float distance)
    {
        //blah
    }

This declares that the function should export a C style interface (extern C) and the name should not be mangled by the compiler (__declspec(dllexport)). For further details see the [MSDN __declspec(dllexport) documentation](https://msdn.microsoft.com/en-us/library/a90k134d.aspx).

Writing the body of a wrapper is relatively simple. Dissecting the [GenerateOffsetPolygon](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L107) method for an example...

Convert the data from whatever form C# supplied, to the form we need. In this case that's just a simple cast and pointer dereference to get a CGAL class.

    SkeletonHandle* handle = (SkeletonHandle*)opaqueHandle;
    Ss& ss = *(handle->Skeleton);

Now the actual call out to CGAL. In this case it's pretty trivial, just pass in two parameters.

    PolygonPtrVector offset_polygons = CGAL::create_offset_polygons_2<Polygon_2>(distance, ss);

The previous step created a CGAL result which can't be directly passed back to C#. There are two choices here, wrap it up in a struct and pass back an opaque pointer (e.g. as with the [SkeletonHandle](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L102)) or copy the data out of the CGAL result into a form C# can understand. This example takes the second approach.

    //Result we will pass back to C#
    PolyArray result;
    result.length = offset_polygons.size();
    result.start = new Poly[offset_polygons.size()]; // <-- Creating an array in C++! Unmanaged memory!

    //Enumerate everything in the CGAL result
    for (int i = 0; i < offset_polygons.size(); i++)
    {
        //Get some handy pointers (copy from/copy to)
        PolygonPtr polygon = offset_polygons[i];
        Poly* resultPoly = &result.start[i];

        //Create the destination array to put the data into
        resultPoly->verticesCount = polygon->size();
        resultPoly->vertices = new float[resultPoly->verticesCount * 2];

        //Copy the vertex data into the float array
        for (int v = 0; v < polygon->size(); v++)
        {
            Point point = polygon->vertex(v);
            resultPoly->vertices[v * 2] = point.x();
            resultPoly->vertices[v * 2 + 1] = point.y();
        }
    }

    //Return this data back to C#
    return result;

This returns the data back to C# in a form it can understand. However there is some unmanaged memory here which could leak, back over on the C# side this data [comes back from C++](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L97) and then in a try finally block the data is [read out in a managed C# array](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L99) finally the unmanaged C++ array is passed back over the the [C++ side](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Dotnet/StraightSkeleton.cs#L121) and [disposed of](https://github.com/martindevans/CGAL_StraightSkeleton_Wrapper/blob/master/CGAL_StraightSkeleton_Wrapper/CGAL_StraightSkeleton_Wrapper.cpp#L160).

## TL;DR

The data copying approach is fairly easy to implement, but incurs *significant* copying overheads (C# -> C++ -> CGAL -> C++ -> C#). Only really suitable for relatively small amounts of data. The direct approach is slightly more annoying to implement (a lot more wrapper methods are needed for manipulating CGAL objects) but saves a lot of copying (C# -> CGAL -> C#).