
# GooseOS

An experimental x86_64 hobby operating system kernel written primarily in the Goose programming language, demonstrating memory-safe, heapless kernel development using compiler-managed data stacks.

## Overview

GooseOS explores how a modern, memory-safe language without garbage collection, heap allocators, or lifetime annotations can power core operating system subsystems. Because Goose compiles directly to a single standalone C file, it integrates cleanly into a freestanding bare-metal build pipeline alongside minimal Assembly and C hardware glue.

## Goals

• Heapless Core Logic: Leverage Goose's lexical data stacks and flat, inline data structures to eliminate kernel heap fragmentation during early boot and core execution.
• Minimal Unsafe Surface: Restrict low-level hardware operations (CPU control registers, interrupts, MMIO, and Port I/O) to a small, auditable Assembly/C Hardware Abstraction Layer (HAL).
• Predictable Performance: Keep kernel data paths (scheduling queues, VFS buffers, network packet parsing) contiguous in memory with zero pointer-chasing overhead.

## Architecture

Like Linux, Rust-based kernels, and other production operating systems, GooseOS separates low-level CPU control from high-level kernel logic:
顯示安全碼
下載 SVG 格式的圖表

## Repository Structure

顯示安全碼
下載 SVG 格式的圖表

## Prerequisites

To build and run GooseOS, you will need:
1. Goose Compiler (goose): Built from aardappel/goose to transpile .goose files into C.
2. Cross-Compiler Toolchain: x86_64-elf-gcc and x86_64-elf-ld (or clang targeting x86_64-unknown-none-elf).
3. Assembler: nasm or gas (GNU Assembler).
4. Emulator & ISO Tools: qemu-system-x86_64, grub-mkrescue, and xorriso.

## Building & Running


1. Build the Kernel

The build pipeline first transpiles the Goose kernel sources into C, then compiles and links them with the freestanding HAL and Assembly boot stubs:
bash
make all
請謹慎使用程式碼。
Under the hood, make executes:
bash
# 1. Transpile Goose kernel to C
goose -o build/kernel.c kernel/main.goose

# 2. Assemble boot & interrupt stubs
nasm -f elf64 boot/boot.s -o build/boot.o

# 3. Compile HAL and transpiled Goose C code in freestanding mode
x86_64-elf-gcc -ffreestanding -nostdlib -mno-red-zone -O2 \
    -c build/kernel.c hal/io.c hal/goose_runtime.c

# 4. Link into final kernel ELF binary
x86_64-elf-ld -T linker.ld -o build/gooseos.elf build/*.o
請謹慎使用程式碼。

2. Run in QEMU

Boot the kernel image in QEMU with serial output routed to your terminal:
bash
make run
# Runs: qemu-system-x86_64 -cdrom build/gooseos.iso -serial stdio -m 256M
請謹慎使用程式碼。

## Writing Kernel Code in Goose

Hardware functions are declared in C (hal/hal.h) and imported into Goose via extern fn:
goose
// kernel/main.goose
extern fn serial_write(msg: string)
extern fn hal_halt()

fn kernel_main() {
    serial_write("Booting GooseOS...\n")
    serial_write("Data stacks initialized without heap allocator.\n")

    loop {
        hal_halt()
    }
}
請謹慎使用程式碼。

## Design Conventions

• No OS Syscalls in Core: Avoid standard library functions that assume a host OS (print, file I/O) until the kernel's own driver interfaces are wired up.
• Static & Flat Data Structures: Long-lived kernel tables (processes, open file descriptors, page frame bitmaps) are allocated in the outermost scope of kernel_main or backed by fixed-size arrays indexed by integer handles.

## Roadmap

• Bootable x86_64 kernel stub with serial console output
• Bare-metal runtime shim for Goose data stack backing memory
• Physical Memory Manager (PMM) & 4-level paging setup
• Hardware timer (PIT/APIC) and keyboard IRQ handling
• Preemptive round-robin task scheduler in Goose
• Basic initramfs and user-space Ring 3 transition

## License

This project is open-source and available under the MIT License.
If you'd like to flesh out the repository next, I can generate:
• The Makefile and linker.ld tailored for transpiling Goose to a freestanding x86_64 ELF binary
• The boot.s and hal/io.c starter files so you have a working serial "Hello World" in QEMU
• A bare-metal goose_runtime.c shim showing how to back Goose's data stacks without mmap
