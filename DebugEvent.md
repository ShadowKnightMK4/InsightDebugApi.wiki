This Sheath Class imports various routines from the Native InsightAPI dll to deal with the DebugEvent Win32 Structure. It inherits from NativeStaticContainer.

DebugEventStatic itself inherits from NativeStaticContainer. The various DebugEvent classes are child classes of this.

class DebugEventStatic: NativeStaticContainer
{
public DebugEventStaticContainer(IntPtr Native);
public DebugEventStaticContainer(IntPtr Native, bool FreeOnCleanup);
protected override void Dispose(bool Disposing);
public ~DebugEventStaticContainer();
public uint ThreadId;
public DebugEventType EventType;
public bool IsEventFrom32BitProcess;

}