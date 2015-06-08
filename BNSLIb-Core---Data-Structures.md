A core part of BNSLib is it's data structures.  There are currently three data structures:

* DynamicArray
* Stack
* CircularBuffer

# DynamicArray

DynamicArray is probably the most used datastructure in all of BNSLib.  It is just like a normal array, except there is no defined size or object!  In other words, you can define an array of "floats" or "stacks" or any structure with no size and have it grow over time.  You can even have an array of a stack of arrays of a circular buffer (try to wrap your head around that!)

To setup DynamicArray by the following calls:<br/>
`DynamicArray your_array;`<br/>
`DynamicArrayInit(your_array, float); // Create an array of floats`<br/>
`// DynamicArrayInit(your_array, int); // Create an array of integers`<br/>
`// DynamicArrayInit(your_array, Stack); // Create an array of stack structs`

To add a new element to the array, use the following call:<br/>
`float x = 5;`<br/>
`DynamicArray(&your_array, &x); // Use pointers. The & symbol takes a variable and returns the memory address of it`<br/>
or<br/>
`DynamicArrayAddEmpty(&your_array); // Adds a new float without defining the value`<br/>

To set an existing element in the array, use the following call: <br/>
`float x = 5;`<br/>
`DynamicArraySet(&your_array, 3, &x); // Sets the element at index 3 to x`<br/>

To get an existing element in the array, use the following call: <br/>

`float* pX;`<br/>
`pX = DynamicArrayGet(&your_array, 3); // Gets the element at index 3 to the pointer pX`<br/>
`float x = *pX` // Convert the pointer to your value.  

Why the use of pointers?  When we use pointers, we don't need to know what type of variable that is being passed, only the fact it's a pointer to a memory location.  When you initialize the array using DynamicArrayInit, there is a macro that figures out how big the struct is and allocates that much memory for each element in the array.  This means any structure can be saved as a dynamicArray, you can even have a dynamicArray of dynamicArrays!  
