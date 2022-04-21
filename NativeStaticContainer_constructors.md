
## public NativeStaticContainer(IntPtr Native);
----------------------
This routine saves the passed pointer to a protected variable that child classes can use as a pointer for the C++ this pointer or memory block. The pointer should be non-null; however it accepts null just fine. Child classes are free to reject null. disposal and cleanup eventually result in a call to C/C++'s free().


##public NativeStaticContainer(IntPtr Native, bool FreeOnCleanup);
-------------------
This routine saves the passed pointer to a protected variable that child classes can use as a pointer for the C++ this pointer or memory block. The pointer should be non-null; however it accepts null just fine. Child classes are free to reject null. disposal and cleanup eventually may result in a call to C/C++'s free() if FreeOnCleanup is passed.  

IMPORTANT! If one is wrapping a native class that requires a dedicated cleanup routine - for example, InsightProcess/PsProcessInformation, the protected disposal routine will need to be overwritten with code that calls the correct destroy routine. 

