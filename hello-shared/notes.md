# Notes

Toolchain: Buildroot aarch64--glibc--stable-2024.05-1 (GCC 13.3.0), prefix aarch64-linux-.
The Makefile accepts CROSS_COMPILE; with the SDK bin directory on PATH, use make CROSS_COMPILE=aarch64-linux-.

message.o uses -fPIC so the shared library can be loaded at different addresses. Both outputs are AArch64 ELF files; an x86-64 host cannot execute their instructions natively.

hello has a NEEDED entry for libmessage.so and an undefined print_message symbol. libmessage.so defines print_message and needs libc.so.6 for puts.

There is no embedded runtime search path. On a compatible AArch64 system, place hello and libmessage.so together and run LD_LIBRARY_PATH=. ./hello from that directory. The optional target run was not performed.
