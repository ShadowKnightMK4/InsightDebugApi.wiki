The Windows DebugEvent Structure has several classes in the InsightSheath wrapper related to it.  This is an index of them.

## [DebugEventStaticContainer](https://github.com/ShadowKnightMK4/InsightDebugApi/wiki/DebugEventStaticContainer)
This is what the other debug event related classes subclass from.

## [DebugEvent](https://github.com/ShadowKnightMK4/InsightDebugApi/wiki/DebugEvent-class)
This class subclasses from DebugEventStaticContainer. It is usedhold a pointer to a [DEBUG_EVENT](https://docs.microsoft.com/en-us/windows/win32/api/minwinbase/ns-minwinbase-debug_event) native structure and provide wrappers to access the various events and members.
