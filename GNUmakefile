# Nuke built-in rules.
.SUFFIXES:

# Delete the target of a failed recipe.
.DELETE_ON_ERROR:

# GNU make before 3.81 takes this for an undefined variable.
ifeq ($(or yes),)
    $(error GNU make 3.81 or later is required)
endif

# This is the name that our final executable will have.
# Change as needed.
override OUTPUT := efi-template

# Target architecture to build for. Default to x86_64.
ARCH := x86_64

# Install prefix; /usr/local is a good, standard default pick.
PREFIX := /usr/local

# The goals to make: those given, as make itself records them, or else the
# default one.
override GOALS := $(if $(filter default,$(origin MAKECMDGOALS)),$(MAKECMDGOALS),all)

# Check if the architecture is supported, unless only running distclean,
# which does not use it.
ifneq ($(filter-out distclean,$(GOALS)),)
    ifeq ($(filter $(ARCH),ia32 aarch64 loongarch64 riscv64 x86_64),)
        $(error Architecture $(ARCH) not supported)
    endif
endif

# Default user QEMU flags. These are appended to the QEMU command calls.
QEMUFLAGS := -m 2G

# Per-architecture user controllable QEMU flags.
ifneq ($(filter $(ARCH),ia32 x86_64),)
    QEMU_MACHINE := -M q35
    # Uncomment this line and comment out/remove the xHCI/USB keyboard/mouse
    # block below if the program does not support xHCI/USB and wants legacy
    # PS/2 keyboard and mouse instead.
    #QEMU_DEVICES :=
    QEMU_DEVICES := \
        -device qemu-xhci \
        -device usb-kbd \
        -device usb-mouse
    QEMU_CPU :=
else
    QEMU_MACHINE := -M virt
    QEMU_CPU :=
    ifeq ($(ARCH),aarch64)
        QEMU_CPU := -cpu cortex-a72
    endif
    ifeq ($(ARCH),riscv64)
        QEMU_CPU := -cpu rv64
    endif
    ifeq ($(ARCH),loongarch64)
        QEMU_CPU := -cpu la464
    endif
    QEMU_DEVICES := \
        -device ramfb \
        -device qemu-xhci \
        -device usb-kbd \
        -device usb-mouse
endif

override QEMUFLAGS := \
    $(QEMU_MACHINE) \
    $(QEMU_CPU) \
    $(QEMU_DEVICES) \
    $(QEMUFLAGS)
override QEMU_UEFI_FW := \
    -drive if=pflash,unit=0,format=raw,file=edk2-ovmf-bins/ovmf-code-$(ARCH).fd,readonly=on

# Internal architecture specific variables that should not be changed by the
# user. QEMU calls ia32 i386.
override QEMU_ARCH := $(subst ia32,i386,$(ARCH))
ifeq ($(ARCH),ia32)
    override EFI_BOOT_FILE := BOOTIA32.EFI
endif
ifeq ($(ARCH),x86_64)
    override EFI_BOOT_FILE := BOOTX64.EFI
endif
ifeq ($(ARCH),aarch64)
    override EFI_BOOT_FILE := BOOTAA64.EFI
endif
ifeq ($(ARCH),riscv64)
    override EFI_BOOT_FILE := BOOTRISCV64.EFI
endif
ifeq ($(ARCH),loongarch64)
    override EFI_BOOT_FILE := BOOTLOONGARCH64.EFI
endif

# User controllable toolchain and toolchain prefix.
TOOLCHAIN :=
TOOLCHAIN_PREFIX :=
ifneq ($(TOOLCHAIN),)
    ifeq ($(TOOLCHAIN_PREFIX),)
        TOOLCHAIN_PREFIX := $(TOOLCHAIN)-
    endif
endif

# User controllable C compiler command.
ifneq ($(TOOLCHAIN_PREFIX),)
    CC := $(TOOLCHAIN_PREFIX)gcc
else
    CC := cc
endif

# User controllable objcopy command.
OBJCOPY := $(TOOLCHAIN_PREFIX)objcopy

# Defaults overrides for variables if using "llvm" as toolchain.
ifeq ($(TOOLCHAIN),llvm)
    CC := clang
endif

# User controllable C flags.
CFLAGS := -g -O2 -pipe

# User controllable C preprocessor flags. We set none by default.
CPPFLAGS :=

ifneq ($(filter $(ARCH),ia32 x86_64),)
    # User controllable nasm command and flags.
    NASM := nasm
    NASMFLAGS := -g
endif

# User controllable linker flags. We set none by default.
LDFLAGS :=

# The goals other than cleaning and uninstalling, which need neither the
# dependencies nor a toolchain.
override BUILD_GOALS := $(filter-out clean distclean uninstall,$(GOALS))

# Ensure the dependencies have been obtained, and set up the toolchain
# helper, naming the toolchain that it checks, and LLD for Clang to link with.
ifneq ($(BUILD_GOALS),)
    ifeq ($(wildcard .deps-obtained),)
        $(error Please run the ./get-deps script first)
    endif
    include gmake-toolchain-helper/init.mk
    $(call TCH_TOOLCHAIN,CC,CFLAGS,,LDFLAGS,use TOOLCHAIN=llvm or a cross compiler for $(ARCH) with TOOLCHAIN_PREFIX,OBJCOPY,ELF,lld)
endif

# Internal C flags that should not be changed by the user.
override CFLAGS += \
    -Wall \
    -Wextra \
    -std=gnu11 \
    -ffreestanding \
    -fno-builtin \
    -fno-exceptions \
    -fno-asynchronous-unwind-tables \
    -fno-unwind-tables \
    -fno-common \
    -fno-strict-aliasing \
    -fno-stack-protector \
    -fno-stack-check \
    -fshort-wchar \
    -fPIE \
    -fvisibility=hidden \
    -ffunction-sections \
    -fdata-sections

# Internal C preprocessor flags that should not be changed by the user.
override CPPFLAGS := \
    -nostdinc \
    -include hidden.h \
    -I src \
    -I picoefi/include \
    -isystem freestanding-c-hdrs/include \
    $(CPPFLAGS) \
    -MD \
    -MP

ifneq ($(filter $(ARCH),ia32 x86_64),)
    # Internal nasm flags that should not be changed by the user.
    override NASMFLAGS := \
        $(patsubst -g,-g -F dwarf,$(NASMFLAGS)) \
        -i src/ \
        -Wall
endif

# Internal linker flags that should not be changed by the user.
override LDFLAGS += \
    -nostdlib \
    -Wl,-pie \
    -Wl,-z,text \
    -Wl,-z,max-page-size=0x1000 \
    -Wl,-z,noexecstack \
    -Wl,--gc-sections \
    -Wl,--build-id=none \
    -Wl,--hash-style=gnu \
    -Wl,-T,picoefi/src/$(ARCH)/link_script.lds

# Architecture specific internal flags, and the macro that compilers define
# for the architecture, which the toolchain helper checks for, with those of
# the flags that pick it, the oldest LLD that links correctly, and the flags
# that the toolchain helper is to build with where the linker otherwise links
# wrongly or not at all.
override ARCH_MACRO :=
override ARCH_FLAGS :=
override MIN_LLD :=
override FAILED_LINK_RETRY_FLAGS :=
ifeq ($(ARCH),ia32)
    override CFLAGS += \
        -m32 \
        -march=i686 \
        -mno-80387 \
        -mno-mmx \
        -malign-double
    override LDFLAGS += \
        -Wl,-m,elf_i386
    override NASMFLAGS := \
        -f elf32 \
        $(NASMFLAGS)
    override ARCH_MACRO := __i386__
    override ARCH_FLAGS := -m32
endif
ifeq ($(ARCH),x86_64)
    override CFLAGS += \
        -m64 \
        -march=x86-64 \
        -mno-80387 \
        -mno-mmx \
        -mno-sse \
        -mno-red-zone
    override LDFLAGS += \
        -Wl,-m,elf_x86_64
    override NASMFLAGS := \
        -f elf64 \
        $(NASMFLAGS)
    override ARCH_MACRO := __x86_64__
    override ARCH_FLAGS := -m64
endif
ifeq ($(ARCH),aarch64)
    # The UEFI AArch64 binding reserves x18.
    override CFLAGS += \
        -mcpu=generic \
        -march=armv8-a+nofp+nosimd \
        -mlittle-endian \
        -mcmodel=small \
        -ffixed-x18
    override LDFLAGS += \
        -Wl,-m,aarch64elf
    override ARCH_MACRO := __aarch64__
endif
ifeq ($(ARCH),riscv64)
    override LDFLAGS += \
        -Wl,-m,elf64lriscv
    override ARCH_MACRO := __riscv_xlen 64
    override ARCH_FLAGS := -mabi=lp64 -march=rv64imac
    # LLD 9 misaligns code that is left to linker relaxation to align.
    override MIN_LLD := 10
    # Some linkers misalign or do not link code that is left to linker
    # relaxation to align, so build without relaxation where they do.
    override FAILED_LINK_RETRY_FLAGS := -Wa,-mno-relax -mno-relax
endif
ifeq ($(ARCH),loongarch64)
    # -msoft-float, unlike -mfpu=none, also overrides a -mdouble-float or
    # -msingle-float in CFLAGS, which take effect wherever they appear.
    override CFLAGS += \
        -mabi=lp64s \
        -march=loongarch64 \
        -msoft-float
    override LDFLAGS += \
        -Wl,-m,elf64loongarch
    override ARCH_MACRO := __loongarch_grlen 64
    # Some linkers misalign or do not link code that is left to linker
    # relaxation to align, so build without relaxation where they do.
    override FAILED_LINK_RETRY_FLAGS := -Wa,-mno-relax -mno-relax
endif

# Check the toolchain, and add the flags that depend on it, for the goals that
# build something.
ifneq ($(BUILD_GOALS),)
    # Check the toolchain with the internal flags, which also makes Clang
    # target the architecture, which it calls i686 for ia32, and link with LLD
    # unless LDFLAGS picks another linker.
    $(call TCH_FLAGS,the application,$(ARCH),$(subst ia32,i686,$(ARCH))-unknown-none-elf,$(ARCH_MACRO),$(ARCH_FLAGS))
    $(call TCH_LINKER,$(MIN_LLD))
    ifneq ($(filter $(ARCH),ia32 x86_64),)
        # Have the toolchain helper check nasm too.
        $(call TCH_TOOL,NASM,the application,)
    endif

    # Flags that depend on the toolchain.
    override CFLAGS += \
        $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fno-stack-clash-protection)

    # Architecture specific flags that depend on the toolchain.
    ifeq ($(ARCH),ia32)
        override CFLAGS += \
            $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)
        # Clang below 9 takes -malign-double and ignores it, which lays out
        # every firmware structure with a 64 bit member wrong, so check the
        # alignment rather than the flag.
        $(call TCH_DRIVER_COMPILES_SOURCE,CC,struct s { char c; long long x; }; typedef char t[sizeof(struct s) == 16 ? 1 : -1];,The compiler takes -malign-double$(TCH_COMMA) but does not align 64 bit types to 8 bytes)
    endif
    ifeq ($(ARCH),x86_64)
        override CFLAGS += \
            $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)
        # Older GCCs need this for ms_abi calls. Clang has no such flag.
        ifneq ($(TCH_CC_IS_CLANG),yes)
            override CFLAGS += \
                -maccumulate-outgoing-args
        endif
    endif
    ifeq ($(ARCH),aarch64)
        override CFLAGS += \
            $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mbranch-protection=none)
        # Clang does not take this ABI name.
        ifneq ($(TCH_CC_IS_CLANG),yes)
            override CFLAGS += \
                $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mabi=lp64)
        endif
        # Only the linker can work around Cortex-A53 erratum 843419.
        override LDFLAGS += \
            -Wl,--fix-cortex-a53-843419
    endif
    ifeq ($(ARCH),riscv64)
        # Compilers reject this ISA with control flow protection on.
        override CFLAGS += \
            $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-fcf-protection=none)
        # Name Zicsr and Zifencei only if the compiler knows them, as older
        # ones have them in the base ISA. The whole compile is checked, as the
        # flag is not always named when an instruction set is rejected. GNU as
        # 2.38 and later do not have them there, unless told to follow the ISA
        # spec that did, which older ones do not know of.
        override CFLAGS += \
            $(or $(call TCH_DRIVER_COMPILES_WITH,CC,-mabi=lp64 -march=rv64imac_zicsr_zifencei),$(ARCH_FLAGS) $(call TCH_DRIVER_COMPILES_WITH,CC,-Wa$(TCH_COMMA)-misa-spec=2.2))
        # Clang called this code model "small" before the ISA's own name.
        override CFLAGS += \
            $(call TCH_DRIVER_FIRST_ACCEPTED_COMPILE_FLAG,CC,-mcmodel=medlow -mcmodel=small)
        # The UEFI RISC-V binding forbids relying on unaligned accesses.
        # Compilers without the flag never make them.
        override CFLAGS += \
            $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mstrict-align)
        # Keep linker relaxation away from gp, which nothing sets up. Linkers
        # without the flag only use gp if the script defines __global_pointer$.
        override LDFLAGS += \
            $(call TCH_LINKER_HAS_FLAG,--no-relax-gp)
    endif
    ifeq ($(ARCH),loongarch64)
        # Clang 16 takes the soft float flags but still records the double
        # float ABI, which no linker mixes with soft float objects, so read
        # the ABI out of the ELF header it writes.
        $(call TCH_DRIVER_ELF_FLAGS,CC,*1,The compiler takes -mabi=lp64s$(TCH_COMMA) but does not record the soft float ABI)
        # Do not go through the GOT for external symbols where the compiler
        # can help it. Clang had its flag before the architecture existed.
        ifeq ($(TCH_CC_IS_CLANG),yes)
            override CFLAGS += \
                -fdirect-access-external-data
        else
            override CFLAGS += \
                $(call TCH_DRIVER_HAS_COMPILE_FLAG,CC,-mdirect-extern-access)
        endif
        # Clang called this code model "small" before the ISA's own name.
        override CFLAGS += \
            $(call TCH_DRIVER_FIRST_ACCEPTED_COMPILE_FLAG,CC,-mcmodel=normal -mcmodel=small)
    endif

    # Tell the compiler as well if it takes the flag, as it otherwise passes
    # its own default on to the linker.
    override LDFLAGS += \
        $(call TCH_DRIVER_HAS_LINK_FLAG,-pie)

    # Pack relative relocations where the linker can and objcopy takes them, as
    # RELR tables take a fraction of the room.
    override LDFLAGS += \
        $(call TCH_PACK_RELATIVE_RELOCS)

    # Check that the linker links correctly, now that the flags are final,
    # and follows linker scripts, as the build links with its own.
    $(call TCH_TEST_LINK,script,$(FAILED_LINK_RETRY_FLAGS))
endif

# Use "find" to glob all *.c, *.S, and *.asm files in the tree
# (except the src/arch/* directories, as those are gonna be added
# in the next step).
override SRCFILES := $(shell find -L src freestanding-lgrt/src picoefi/src/$(ARCH) -type f ! -path 'src/arch/*' 2>/dev/null | LC_ALL=C sort)
# Add architecture specific files, if they exist.
override SRCFILES += $(shell find -L src/arch/$(ARCH) -type f 2>/dev/null | LC_ALL=C sort)
# Obtain the object and header dependencies file names.
override CFILES := $(filter %.c,$(SRCFILES))
override ASFILES := $(filter %.S,$(SRCFILES))
override OBJ := $(addprefix obj-$(ARCH)/,$(CFILES:.c=.c.o) $(ASFILES:.S=.S.o))
override HEADER_DEPS := $(addprefix obj-$(ARCH)/,$(CFILES:.c=.c.d) $(ASFILES:.S=.S.d))
ifneq ($(filter $(ARCH),ia32 x86_64),)
override NASMFILES := $(filter %.asm,$(SRCFILES))
override OBJ += $(addprefix obj-$(ARCH)/,$(NASMFILES:.asm=.asm.o))
override HEADER_DEPS += $(addprefix obj-$(ARCH)/,$(NASMFILES:.asm=.asm.d))
endif

# Default target. This must come first, before header dependencies.
.PHONY: all
all: bin-$(ARCH)/$(OUTPUT).efi

# Include header dependencies.
-include $(HEADER_DEPS)

# Each kind of file depends on records of the variables it is built with,
# named after them, which the toolchain helper remakes when they change.
override TCH_RECORDS := $(addprefix obj-$(ARCH)/,CC OBJCOPY CFLAGS CPPFLAGS LDFLAGS OBJ)
ifneq ($(filter $(ARCH),ia32 x86_64),)
override TCH_RECORDS += obj-$(ARCH)/NASM obj-$(ARCH)/NASMFLAGS
endif
ifneq ($(BUILD_GOALS),)
    include gmake-toolchain-helper/records.mk
endif

# Rule to convert the final ELF executable to a .EFI PE executable.
bin-$(ARCH)/$(OUTPUT).efi: bin-$(ARCH)/$(OUTPUT) GNUmakefile obj-$(ARCH)/OBJCOPY
	mkdir -p "$(dir $@)"
	$(OBJCOPY) -O binary $< $@

# Link rules for the final executable.
bin-$(ARCH)/$(OUTPUT): GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/LDFLAGS obj-$(ARCH)/OBJ picoefi/src/$(ARCH)/link_script.lds $(OBJ)
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(LDFLAGS) $(OBJ) -o $@

# The compiler may emit calls to the memory functions and the compiler
# runtime that LTO does not account for, so never build those with LTO.
obj-$(ARCH)/src/memory.c.o obj-$(ARCH)/freestanding-lgrt/src/freestanding-lgrt.c.o: override CFLAGS += -fno-lto

# PicoEFI's relocator, which entry.S calls before anything is relocated, is
# never built with LTO either, so that no other code is mixed into it.
obj-$(ARCH)/picoefi/src/$(ARCH)/reloc.c.o: override CFLAGS += -fno-lto

# Compilation rules for *.c files.
obj-$(ARCH)/%.c.o: %.c GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS) -c $< -o $@

# Compilation rules for *.S files.
obj-$(ARCH)/%.S.o: %.S GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/CPPFLAGS
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(CPPFLAGS) -c $< -o $@

ifneq ($(filter $(ARCH),ia32 x86_64),)
# Compilation rules for *.asm (nasm) files.
obj-$(ARCH)/%.asm.o: %.asm GNUmakefile obj-$(ARCH)/NASM obj-$(ARCH)/NASMFLAGS
	mkdir -p "$(dir $@)"
	$(NASM) $(NASMFLAGS) -MD $(@:.o=.d) -MP $< -o $@
endif

# Rules to download the UEFI firmware per architecture for testing.
.INTERMEDIATE: edk2-ovmf-bins.tar.gz
edk2-ovmf-bins.tar.gz:
	curl -fL -o $@ https://github.com/osdev0/edk2-ovmf-stable-bins/releases/latest/download/edk2-ovmf-bins.tar.gz

edk2-ovmf-bins: edk2-ovmf-bins.tar.gz
	rm -rf edk2-ovmf-bins
	gunzip < edk2-ovmf-bins.tar.gz | tar -xf -

# Rules for running our executable in QEMU.
.PHONY: run
run: all edk2-ovmf-bins
	mkdir -p boot/EFI/BOOT
	cp bin-$(ARCH)/$(OUTPUT).efi boot/EFI/BOOT/$(EFI_BOOT_FILE)
	qemu-system-$(QEMU_ARCH) \
		-drive file=fat:rw:boot \
		$(QEMUFLAGS) \
		$(QEMU_UEFI_FW)
	rm -rf boot

# Remove object files, the final executable, and what an interrupted run left.
.PHONY: clean
clean:
	rm -rf bin-$(ARCH) obj-$(ARCH) boot

# Remove everything built and generated including downloaded dependencies.
.PHONY: distclean
distclean:
	rm -rf bin-* obj-* .deps-obtained .cache compile_commands.json freestanding-c-hdrs freestanding-lgrt gmake-toolchain-helper picoefi boot edk2-ovmf-bins edk2-ovmf-bins.tar.gz

# Install the final built executable to its final on-root location. Not
# install(1), which takes other arguments on illumos and Solaris.
.PHONY: install
install: all
	mkdir -p "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)"
	cp bin-$(ARCH)/$(OUTPUT).efi "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH).efi"
	chmod 644 "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH).efi"

# Try to undo whatever the "install" target did.
.PHONY: uninstall
uninstall:
	rm -f "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)/$(OUTPUT)-$(ARCH).efi"
	rmdir "$(DESTDIR)$(PREFIX)/share/$(OUTPUT)" 2>/dev/null || :
