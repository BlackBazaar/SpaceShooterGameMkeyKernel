# Space Shooter Game - Kernel Edition (C + NASM)

A Space Shooter game that runs as a **32-bit x86 bare-metal kernel**. The kernel entry code is written in NASM assembly, the game itself in C, and the result is booted directly in the QEMU emulator.

## Repository contents

| Path | Description |
| --- | --- |
| `MkeyProject/` | Kernel project (assembly entry point, linker script and C sources) |
| `kernel.c (main file in MkeyProject).txt` | Copy of the main source file, kept here for quick reading |
| `Space Shooter Game.pdf` | Project documentation |
| `Readme.txt` | Original run notes |

## Requirements

- NASM
- GCC with 32-bit support (`-m32`)
- GNU ld
- QEMU (`qemu-system-i386`)

## Build and run

```bash
git clone https://github.com/BlackBazaar/SpaceShooterGameMkeyKernel.git
cd SpaceShooterGameMkeyKernel/MkeyProject

nasm -f elf32 kernel.asm -o kasm.o
gcc -fno-stack-protector -m32 -c kernel.c -o kc.o
ld -m elf_i386 -T link.ld -o kernel kasm.o kc.o
qemu-system-i386 -kernel kernel
```

## Tech stack

- C
- x86 assembly (NASM)
- QEMU

## Other versions of this game

The same Space Shooter idea was implemented on several platforms:

| Version | Platform |
| --- | --- |
| [SpaceShooterGameBaseKernel](https://github.com/BlackBazaar/SpaceShooterGameBaseKernel) | Bare-metal kernel (C), base kernel project |
| [SpaceShooterGameMkeyKernel](https://github.com/BlackBazaar/SpaceShooterGameMkeyKernel) | Bare-metal 32-bit kernel (C + NASM), run in QEMU |
| [SpaceShooterGameOpenGL](https://github.com/BlackBazaar/SpaceShooterGameOpenGL) | C++ with OpenGL (freeglut) |
| [SpaceShooterGameWindows-graphics-mode-WinBGI](https://github.com/BlackBazaar/SpaceShooterGameWindows-graphics-mode-WinBGI) | C++ with WinBGI graphics |
| [SpaceShooterGameWindows-console-mode](https://github.com/BlackBazaar/SpaceShooterGameWindows-console-mode) | C++ Windows console |

---

**Author:** Umut Kuruluk · [Portfolio](https://www.umutkuruluk.com/en/projects) · [LinkedIn](https://www.linkedin.com/in/umut-kuruluk/)
