# VM Development roadmap

The VM development roadmap is divided in milestones with features and bug fixes
that are mandated by the release cycle of each new Pharo version. In addition
to these required bug fixes and features, there are parallel features that are
desirable by the community, but they are currently not a development priority.

----------------------------------
## Pharo 8 VM development roadmap

### Usable replacement of the non-headless VM
The headless VM executable must be an usable replacement of the current VM for running Pharo 8 images using SDL2 as the display backend. This involves the following features:
- Drag an drop of an image file to the VM executable program (OS X and Windows).
- Parse the same command line options as the headfull VM. Command line options removed or deprecated should be silently ignore to support seamlessly the usage of this VM in a CI environment for the image (e.g: SmalltalkCI).
- Allow specifying an image file that is always executed for deploying a final program.
- Automatically selection of an image file when there is a single image.
- Selecting the image file with a dialog when double clicked, and there is no image to load, or multiple ambiguous image (OS X and Windows).

### Stability
The headless VM for Pharo 8 should be stable and reliable in terms of being
usable for everyday work with a Pharo image. This VM should have at least the
same level of stability as current headfull VM. This requirement may be
difficult to achieve for the given deadlines, so some compromises should be
expected.

----------------------------------------------
## Pharo 9 and beyond VM development roadmap
Here goes a list with bug fixes and feature that are required for the VM for
future version of the VM.

### Remove the heartbeat and use a Global Interpreter Lock (GIL)
The VM is constantly polling events and the scheduling through the usage of a
heartbeat thread for interrupting the VM. The usage of polling makes the VM
hard to integrate in some platforms, specially in mobile platforms (Android,
iOS), where the operating system events are delivered only through callbacks.
This constant polling also has a negative impact on battery consumption on
laptops, and excess CPU usage in cloud environments (increased cost). For this
reasons, we would like to remove the heartbeat and introduce a global
interpreter lock for having a single OS thread owning the VM at the time.

This refactoring introduces several technical difficulties that need to be solved, such as the following problems:
- How to schedule delays without a hearbeat?
- How and when to preempt Pharo processes?

-------------------------------------------------------------
## Desirable VM features/bug fixes, and community wish list.

### Coding style cleanup of existing code
The coding style of the existent VM code is not clearly defined and there are
several programming inconsistencies in the VM code. This inconsistencies are
mostly cosmetic, but there are also inconsistencies and the lack of guidelines
in important issues such as how to handle newly allocated memory, handling
strings in a safe way to avoid buffer overflows and security issues, how the C
code of the VM should be factored and tested. This cleanup is not a priority
because of the small current workforce working on the VM itself. In addition to
cleanup the coding style of the manually written C code, the coding style of
the generated Slang code should also be cleaned.

However, newly written code should start following some set of guidelines. A VM
is a core piece of software whose programming requires a strict discipline.

### Embeddable VM
An embeddable VM is a desirable feature calling Pharo from in betwee

### Support for compiling with Microsoft Visual C compiler (MSVC) in Windows
The standard way for compiling for Windows is to use the Microsoft
toolchain. With CMake we should be able to generate Visual Studio solutions
for compiling in Windows easily. Since Visual Studio 2017 there is direct
support for using CMake in the Microsoft IDE.

Supporting MSVC requires doing the following changes:
- Make the usage of Cygwin optional on the CMake script.
- Fix Slang code generation issues for MSVC.
- Debug and fix compilation

In terms of the external dependencies, dependencies that are loaded through
the FFI do not need to be compiled with MSVC. This is possible because each DLL
in Windows have an isolated symbol table, so incompatibilities between
compilers are not a big of an issue on Window.

### Doxygen generated documentation
The public and internal code of the VM should be documented. Using doxygen for
documenting in C/C++ projects is a standard way for doing this.
