<!-- @format -->

# Tipos de Instalación de Linux

## Instalación Nativa (Bare Metal)

La **instalación nativa (bare metal)** es aquella en la que el SO es instalado
directamente en el dispositivo, específicamente en el disco duro.

Para instalar un SO operativo se requiere crear un medio de instalación, con el
SO operativo a instalar. Existen varias herramientas para crear medios de
instalación, tales como:

- **Rufus:** Disponible en Windows. Ofrece opciones adicionales para SO's
  Windows.

- **Ventoy:** Disponible en Windows y Linux. Permite un medio multi-boot, es
  decir, un medio con imágenes (ISO's) de múltiples SO's.

- **Balena Etcher:** Disponible en Windows, Linux y macOS. Permite crear medios
  booteables en casi cualquier medio, especialmente tarjetas SD. No soporta la
  creación de medios para SO's Windows.

- **WoeUSB:** Disponible en Linux. Permite crear medios booteables de Windows en
  Linux.

### Dual-Boot/Multi-Boot

Por lo general, a las computadoras se le pueden instalar múltiples SOs, ya sea
en el mismo disco duro (diferentes particiones) o en diferentes. Se puede
utilizar el _boot manager_ del BIOS/UEFI o instalar un _boot loader_ como GRUB
para decidir que SO operativo bootear (arrancar).

#### Dual-Boot/Multi-Boot Layouts

##### UEFI/GPT

```text
NAME   SIZE TYPE FSTYPE LABEL  MOUNTPOINT
sda    477G disk
├─sda1 512M part vfat          /boot/efi  # EFI system. Can be /boot or /efi too
├─sda2 200G part ntfs    Win11 /windows   # Windows OS (C:)
├─sda3 130G part ext4          /          # Linux root
├─sda4 131G part ext4          /home      # Linux home (optional)
└─sda5  16G part swap          [SWAP]     # Linux swap (recommended)
```

##### BIOS/MBR

```text
NAME    SIZE TYPE FSTYPE LABEL   MOUNTPOINT
sda     477G disk
├─sda1  100M part vfat   WinBoot            # Windows boot
├─sda2  200G part ntfs   Win10   /windows   # Windows OS (C:)
├─sda3  130G part ext4           /          # Linux root
├─sda4    1k part                           # Extended partition
└──sda5 131G part ext4           /home      # Linux home (optional)
└──sda6  16G part swap           [SWAP]     # Linux swap (recommended)
```

##### BIOS/GPT

```text
NAME    SIZE TYPE FSTYPE LABEL     MOUNTPOINT
sda     477G disk
├─sda1  512M part vfat   bios_grub            # GRUB core (needed for BIOS on GPT)
├─sda2  200G part ntfs   Win10     /windows   # Windows OS (C:)
├─sda3  130G part ext4             /          # Linux root
├─sda4  147G part ext4             /home      # Linux home (optional)
```

## Máquina Virtual (Virtualización)

> [!IMPORTANT]
>
> Para usar máquinas virtuales (VM), es necesario que tu computadora tenga
> soporte para Hyper-V y que esté se encuentre habilitado en el BIOS/UEFI.

La **virtualización** consiste en instalar múltiples sistemas operativos para
que corran simultáneamente, compartiendo recursos del sistema. Esto se hace
mediante la tecnología **Hyper-V** y un software **máquina virtual (VM)**.
Existen dos tipos de hypervisor:

- **Hypervisor tipo 2:** Consiste en ejecutar un software de virtualización tal
  como VirtualBox, VMware o Hyper-V instalado en un SO operativo. Este software
  permite instalar y múltiples SOs operativo encima de otro SO, permitiéndote
  dividir los recursos de la máquina y los SO's entre sí.

- **Hypervisor tipo 1:** También llamado enfoque "bare metal". Consiste en
  utilizar un software instalado directamente en una máquina, (típicamente un
  servidor) tales como KVM, RHEV, Xen, o VMware vSphere. Este software permite
  instalar, administrar y ejecutar múltiples SO's simultáneamente. Esta solución
  es usada principalmente en servidores, debido a que garantiza un mayor
  rendimiento y escalabilidad frente a _hypervisor tipo 2_.

## WSL (Windows Subsystem for Linux)

**WSL (Windows Subsystem for Linux)** es una funcionalidad de Windows que
permite correr un entorno de Linux en Windows 10/11, sin la necesidad de
máquinas virtuales o dual-boot. Existen dos versiones

- **WSL 1:** Utiliza una capa de traducción para ejecutar binarios Linux en
  Windows, pero no incluye un núcleo Linux completo. Proporciona un entorno
  Linux básico, pero con algunas limitaciones, como un rendimiento más lento y
  una compatibilidad limitada con las llamadas al sistema.

- **WSL 2:** Utiliza un núcleo Linux real, que se ejecuta dentro de una máquina
  virtual (VM) de utilidades ligeras, para proporcionar una experiencia Linux
  más nativa en Windows. Ofrece un rendimiento mejorado, compatibilidad total
  con las llamadas al sistema y una mejor integración con Windows. WSL 2 es la
  versión actual por defecto al instalar una distribución de Linux.

## Live USB/CD

Un **live USB o CD** permite tener un medio externo con un SO que puede ser
booteado (arrancado) desde cualquier computadora, sin necesidad de instalarlo.
Estos medios pueden ser creados con herramientas tales como Rufus, Ventoy,
Balena Etcher, y WoeUSB.

Una live USB/CD es ideal para pruebas, recuperación de sistemas, o uso temporal.

## Referencias

- Arch Linux Wiki (s.f.). _Partitioning_. Recuperado el 01 de julio de 2025.
  <https://wiki.archlinux.org/title/Partitioning#Example_layouts>

- Arch Linux Wiki (s.f.). _Dual boot with Windows_. Recuperado el 01 de julio
  de 2025. <https://wiki.archlinux.org/title/Dual_boot_with_Windows>

- Arch Linux Wiki (s.f.). _Arch boot process_. Recuperado el 01 de julio
  de 2025. <https://wiki.archlinux.org/title/Arch_boot_process#Boot_loader>

- Microsoft Learn (mayo 21, 2025). _What is the Windows Subsystem for Linux?_.
  <https://learn.microsoft.com/en-us/windows/wsl/about>

- Microsoft Learn (noviembre 19, 2024). _Comparing WSL Versions_.
  <https://learn.microsoft.com/en-us/windows/wsl/compare-versions>
