From dwErrorType in (https://docs.microsoft.com/en-us/windows/wi``n32/api/minwinbase/ns-minwinbase-rip_info).

##  public enum RipErrorType
        `/// Only Error value was set`
        `SleNoType = 0,`

        `/// Invalid data passed to function what caused debugged application to fail`
        `SleError = 0x00000001,`

        `/// Invalid data passed to a function maybe won't cause the application to fail`
        `SleMinorError = 0x00000002,`

        `/// Potentially Invalid data passed to a function but function finished any.`
        `SleWarning = 0x00000003`
  