Hypercomm utilizes a variant of clang-format's Google format as a template for its C++ formatting decisions. Its headers are occasionally order-sensitive, however, so it cannot blindly adopt it.

Largely inherited from Charm++, Hypercomm may utilize `CMK_`-prefixed macros to toggle build-time options, including:
* `CMK_VERBOSE` -- Print additional information that can assist in debugging.
* `CMK_ERROR_CHECKING` -- Enable additional error-checking routines.
* `CMK_SMP` -- Enable code that is specific to SMP builds of Charm++.
