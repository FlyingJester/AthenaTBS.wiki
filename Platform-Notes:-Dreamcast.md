As a just-for-fun project, there is a little work to support the Dreamcast as a target for Athena. Do not complain when this doesn't work, it's just an idea, and has basically no support in Athena.

The two main efforts this requires is wrapping some standard library functions (notable the stdio functions), standard allocators, and making the code 32-bit friendly (since we basically only target 64-bit systems otherwise).

We intend to use libdream (even though the cool kids are using KallistiOS nowadays), as well as newlib 2.0.0 to accomplish this. Functions like puts, printf, and other printing functions will dump to the serial port, and we should look at stealing NewOS or KallistiOS's malloc/free, or implementing our own.

Athena is written in such a way we can run the UI and the server on the same thread, so we can use the dummy backend of libyyymonitor without worry, and we won't need a threading implementation. We may actually want to write a new monitor platform library so that we don't even need C++ for this, since we are just going to dummy out everything about it.

KallistiOS already has ports of every library we need (Opus has just been added). We can't actually use their ports without using KOS, but it at least provides us an example for the libraries.

The ng audio api (a part of the DirectX audio effort) will supply at least some of the audio callback setup we will want for the Dreamcast.

Currently we expect to use an actual sh4-elf-gcc toolchain with GCC 5.1, rather than a sh-elf-gcc one with GCC 3 or GCC 4.2. This means the following command is needed to build Athena for Dreamcast:

`scons --tool-prefix=sh4-elf