Athena is intended to run without issue on Haiku. To this end, it has a native Haiku backend, as well as support via the SDL2 backend.

Of note on Haiku, you must build with the following command:

`setarch x86 scons`

This is because Haiku defaults to gcc2. It has rather new gcc as well, you just need to `setarch x86` to get it (the `x86` is compared to `gcc2`).

This also means that you need to install all dependencies in their x86 variants, such as opus_x86_devel rather than opus_devel (or just opus!).