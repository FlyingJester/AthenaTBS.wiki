Athena is intended to run without issue on Haiku. To this end, it has a native Haiku backend, as well as support via the SDL2 backend.

Of note on Haiku, you must build with the following command:

`setarch x86 scons`

This is because Haiku defaults to gcc2. It has rather new gcc as well, you just need to `setarch x86` to get it (the `x86` is compared to `gcc2`).

This also means that you need to install all dependencies in their x86 variants, such as opus_x86_devel rather than opus_devel (or just opus!).

You can try building with gcc 2 rather than 4.7+, but there are serious concerns about the quality of TCO in earlier versions of gcc. Without good TCO support, Athena will very easily cause stack overflows.

The SDL2 backend is known to have a LOT of flickering under some GPUs. This is a bug in SDL2, and was apparent in a few other games I've worked on. I have no idea how to fix it, and I suspect it doesn't come up that often since most SDL2 games either use the Render system or OpenGL, while Athena does all rendering in its own engine and then pushes this directly to a window surface.

The Haiku backend (which uses BDirectWindow) has problems too. It sometimes renders to the left corner of the screen regardless of window position (as with the SDL2 issues, it's GPU dependent). I have done some work to fix this, but we need more testing on real hardware and different GPUs to declare it fixed.