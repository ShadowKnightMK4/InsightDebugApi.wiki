


####    public abstract class DebugEventStaticContainer : NativeStaticContainer
##        public DebugEventStaticContainer(IntPtr Native)
This routine creates a wrapper to the passed debug event class/struct and lets sets FreeOnCleanup to true.

##        public DebugEventStaticContainer(IntPtr Native, bool FreeOnCleanup): base(Native, FreeOnCleanup);
This routine creates a wrapper to the passed debub event native class/struct and lets the user specify if C/C++()'s free will be called or not.

##        protected override void Dispose(bool disposing);
Overwritten from  [NativeStaticContainer](https://github.com/ShadowKnightMK4/InsightDebugApi/wiki/NativeStaticContainer), this properly disposes of the DebugEvent related struct if the wrapper was called with FreeOnCleanup set to true.

##        ~DebugEventStaticContainer();
Finalizer for the class. Calles the protected disposal routine with the argument of false.
##        public uint ProcessID;
This property returns the ProcessID value of the underlying DebugEvent struct on the native side. This is the ID of the process the Debug Event was triggered from.
##        public uint ThreadID
This property returns the ThreadID value of the underlying DebugEvent struct on the native side. This is the ID of the thread that the debug event was triggered from.
##        public DebugEventType EventType;
This property returns the EventType value from the underlying DebugEvent  struct on the native side.  Once known, you can pass the native pointer to various classes in the sheath to receive a wrapper in dealing with said event.
##        public bool IsEventFrom32BitProcess;
This property triggers a few calls into InsightAPI.dll that compare [GetNativeSystemInfo](https://docs.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getnativesysteminfo) and test for presence of [iswow64process](https://docs.microsoft.com/en-us/windows/win32/api/wow64apiset/nf-wow64apiset-iswow64process) to guess if the process this debug event came from is 32-bit or 64-bit.

In addition to the above routines, it also inherits the routines/properties from the abstract [NativeStaticContainer class](https://github.com/ShadowKnightMK4/InsightDebugApi/wiki/NativeStaticContainer)

