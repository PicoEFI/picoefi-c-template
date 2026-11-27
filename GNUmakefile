# Nuke built-in rules.
.SUFFIXES:

# Delete the target of a failed recipe.
.DELETE_ON_ERROR:

# This is the name that our final executable will have.
# Change as needed.
override OUTPUT := efi-template

# Target architecture to build for. Default to x86_64.
ARCH := x86_64

# Install prefix; /usr/local is a good, standard default pick.
PREFIX := /usr/local

# Check if the architecture is supported, unless only running distclean,
# which does not use it.
ifneq ($(filter-out distclean,$(or $(MAKECMDGOALS),all)),)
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
    # User controllable nasm flags.
    NASMFLAGS := -g
endif

# User controllable linker flags. We set none by default.
LDFLAGS :=

# Ensure the dependencies have been obtained.
ifneq ($(filter-out clean distclean,$(or $(MAKECMDGOALS),default)),)
    ifeq ($(wildcard .deps-obtained),)
        $(error Please run the ./get-deps script first)
    endif
endif

# Stop on a problem the checks below find, unless only cleaning, which needs
# no toolchain.
ifneq ($(filter-out clean distclean,$(or $(MAKECMDGOALS),default)),)
    override TOOLCHAIN_ERROR = $(error $(1))
else
    override TOOLCHAIN_ERROR =
endif

# Check if CC is Clang.
override CC_IS_CLANG := $(shell ! $(CC) --version 2>/dev/null | grep -q '^Target: '; echo $$?)

# Check if CFLAGS enables LTO, decided by the last -flto or -fno-lto.
override CFLAGS_HAS_LTO := $(shell ! printf '%s\n' $(CFLAGS) | grep -E '^-f(no-)?lto(=|$$)' | tail -n 1 | grep -q '^-flto'; echo $$?)

# Macros to check if a flag is supported, used as $(call MACRO,flag), and
# expanding to 1 or 0. A second argument names another spelling.

# The name of a flag, up to any "=", with the dashes after the first made
# optional, as compilers leave the value out or spell the flag differently.
override FLAG_NAME = -$(subst -,-?,$(patsubst -%,%,$(firstword $(subst =, ,$(1)))))

# Look for a diagnostic naming the flag, in the untranslated C locale. The
# name has to stand on its own, as "-pie" would otherwise be found inside
# a complaint about "-no-pie".
override FLAG_IS_NAMED = grep -qE '(error|warning|note):.*[^[:alnum:]]($(call FLAG_NAME,$(1))$(if $(2),|$(call FLAG_NAME,$(2))))([^-[:alnum:]]|$$)'

# Check if the compiler supports a flag when compiling.
override CC_HAS_COMPILE_FLAG = $(shell LC_ALL=C $(CC) $(CFLAGS) $(1) -c -x c /dev/null -o /dev/null 2>&1 >/dev/null | $(call FLAG_IS_NAMED,$(1),$(2)); echo $$?)

# Check if the compiler supports a flag when linking, linking nothing.
override CC_HAS_LINK_FLAG = $(shell LC_ALL=C $(CC) $(CFLAGS) $(LDFLAGS) $(1) -Wl,--version 2>&1 >/dev/null | $(call FLAG_IS_NAMED,$(1),$(2)); echo $$?)

# Check if the linker supports a flag by searching its help, as older GNU
# ld take unknown flags for different ones (-no-pie for -n -o -pie).
override LD_HAS_FLAG = $(shell ! LC_ALL=C $(CC) $(CFLAGS) $(LDFLAGS) -Wl,--help 2>/dev/null | grep -qE '(^|[[:space:]])-?$(1)([[:space:],=[]|$$)'; echo $$?)

# Check if the linker supports a -z keyword, linking nothing, as LLD lists
# none in its help and newer GNU ld stop at --version before warning of
# unknown ones. Any mention counts, as gold does not call it an error.
override LD_HAS_Z_FLAG = $(shell LC_ALL=C $(CC) $(CFLAGS) $(LDFLAGS) -Wl,-z,$(1) -o /dev/null 2>&1 >/dev/null | grep -qE '[^-[:alnum:]]$(1)([^-[:alnum:]]|$$)'; echo $$?)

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

# Make Clang target the freestanding ELF triple of the architecture. Clang
# calls ia32 i686.
ifeq ($(CC_IS_CLANG),1)
    override CC += \
        -target $(subst ia32,i686,$(ARCH))-unknown-none-elf
    # Use LLD unless LDFLAGS picks another linker.
    override LDFLAGS := \
        -fuse-ld=lld \
        $(LDFLAGS)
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

# Architecture specific internal flags.
ifeq ($(ARCH),ia32)
    override CFLAGS += \
        -m32 \
        -march=i686 \
        -mno-mmx \
        -malign-double
    override LDFLAGS += \
        -Wl,-m,elf_i386
    override NASMFLAGS := \
        -f elf32 \
        $(NASMFLAGS)
endif
ifeq ($(ARCH),x86_64)
    override CFLAGS += \
        -m64 \
        -march=x86-64 \
        -mno-mmx \
        -mno-sse \
        -mno-red-zone
    override LDFLAGS += \
        -Wl,-m,elf_x86_64
    override NASMFLAGS := \
        -f elf64 \
        $(NASMFLAGS)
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
endif
ifeq ($(ARCH),riscv64)
    # The ABI comes first, as the instruction set is checked against it.
    override CFLAGS += \
        -mabi=lp64
    override LDFLAGS += \
        -Wl,-m,elf64lriscv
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
endif

# Check that the compiler works with the given flags, as the checks below
# would otherwise blame a missing feature.
override CC_COMPILE_ERROR := $(shell LC_ALL=C $(CC) $(CFLAGS) -c -x c /dev/null -o /dev/null 2>&1 >/dev/null | grep -i 'error:' | head -n 1)
ifneq ($(CC_COMPILE_ERROR),)
    $(call TOOLCHAIN_ERROR,The compiler does not work with the given CFLAGS: $(CC_COMPILE_ERROR))
endif

# Check that the compiler emits ELF objects. Go by the macro for ELF targets,
# as GNU as cannot write an object to standard output. Clang is given an ELF
# target, and before version 17 did not define the macro for all of them.
ifneq ($(CC_IS_CLANG),1)
    override CC_EMITS_ELF := $(shell ! $(CC) $(CFLAGS) -dM -E -x c /dev/null 2>/dev/null | grep -q 'define __ELF__ 1'; echo $$?)
    ifneq ($(CC_EMITS_ELF),1)
        $(call TOOLCHAIN_ERROR,The compiler does not emit ELF objects)
    endif
endif

# Some drivers ignore -fuse-ld on some targets, so look for the name of the
# linker asked for in the banner of the one that runs, on each use.
override CC_FUSE_LD := $(lastword $(filter -fuse-ld=%,$(CFLAGS) $(LDFLAGS)))
override CC_FUSE_LD_NAME := $(firstword $(subst -, ,$(patsubst ld.%,%,$(notdir $(patsubst -fuse-ld=%,%,$(CC_FUSE_LD))))))
# GNU ld calls itself ld, not bfd.
override CC_LD_BANNER_NAME := $(patsubst bfd,ld,$(CC_FUSE_LD_NAME))
override CC_LD_VERSION = $(shell LC_ALL=C $(CC) $(CFLAGS) $(LDFLAGS) -Wl,--version 2>/dev/null | head -n 1)
override CC_RUNS_FUSE_LD = $(shell ! printf '%s\n' '$(subst ',,$(CC_LD_VERSION))' | grep -qiE '(^|[^[:alnum:]])$(CC_LD_BANNER_NAME)([^[:alnum:]]|$$)'; echo $$?)

ifeq ($(CC_IS_CLANG),1)
    # Clang hands freestanding links over to another compiler driver on
    # some targets. Look for the linker flags being passed on as they
    # are, which a linker Clang runs itself would be given translated,
    # as the driver it picks need not be named "gcc" at all. The check
    # is made again below, so it runs on each use. The print flag is
    # kept in a variable, as older makes take a "#" in a call for a
    # comment.
    override CLANG_PRINT_COMMANDS := -\#\#\#
    override CC_LINKS_VIA_DRIVER = $(shell ! $(CC) $(CFLAGS) $(LDFLAGS) -Wl,--version $(CLANG_PRINT_COMMANDS) 2>&1 | grep '^ "' | tail -n 1 | grep -q -- '-Wl,'; echo $$?)

    # If it does, or runs another linker, as Clang 10 and older do for
    # RISC-V, link as for the Linux target, where Clang itself runs the
    # linker asked for, and keep that target's configuration files out.
    # The flag is looked for by compiling, as linking is not checked yet.
    ifneq ($(CC_LINKS_VIA_DRIVER)$(CC_RUNS_FUSE_LD),01)
        override LDFLAGS += \
            -target $(subst ia32,i686,$(ARCH))-linux-gnu
        ifeq ($(call CC_HAS_COMPILE_FLAG,--no-default-config),1)
            override LDFLAGS += \
                --no-default-config
        endif

        # Check that this worked, as the linker flags would otherwise
        # reach a compiler driver that knows nothing of them, or another
        # linker. If no linker runs at all, the check below says why.
        ifeq ($(CC_LINKS_VIA_DRIVER),1)
            $(call TOOLCHAIN_ERROR,The compiler still hands the link over to another compiler driver)
        endif
        ifneq ($(CC_LD_VERSION),)
            ifneq ($(CC_RUNS_FUSE_LD),1)
                $(call TOOLCHAIN_ERROR,The compiler still ignores $(CC_FUSE_LD) and runs another linker: $(CC_LD_VERSION))
            endif
        endif
    endif
endif

# The same for linking, once Clang has a linker it can run.
override CC_LINK_ERROR := $(shell LC_ALL=C $(CC) $(CFLAGS) $(LDFLAGS) -Wl,--version 2>&1 >/dev/null | grep -i 'error:' | head -n 1)
ifneq ($(CC_LINK_ERROR),)
    $(call TOOLCHAIN_ERROR,The linker does not work with the given LDFLAGS: $(CC_LINK_ERROR))
endif

# Check that the linker asked for is the one that runs, in any case.
ifneq ($(CC_FUSE_LD),)
    ifneq ($(CC_RUNS_FUSE_LD),1)
        $(call TOOLCHAIN_ERROR,The compiler ignores $(CC_FUSE_LD) and runs another linker: $(CC_LD_VERSION))
    endif
endif

ifeq ($(call CC_HAS_COMPILE_FLAG,-fno-stack-clash-protection),1)
    override CFLAGS += \
        -fno-stack-clash-protection
endif

# Architecture specific checks.
ifeq ($(ARCH),ia32)
    ifeq ($(call CC_HAS_COMPILE_FLAG,-fcf-protection=none),1)
        override CFLAGS += \
            -fcf-protection=none
    endif
    # GCC needs this flag for interrupt handlers and Clang below 3.9 has
    # no name for it, where only a long double could reach the x87.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mno-80387),1)
        override CFLAGS += \
            -mno-80387
    endif
    # Clang below 9 takes -malign-double and ignores it, which lays out
    # every firmware structure with a 64 bit member wrong, so check the
    # alignment rather than the flag.
    override CC_ALIGNS_64BIT := $(shell ! printf 'struct s { char c; long long x; };\n_Static_assert(sizeof(struct s) == 16, "");\n' | $(CC) $(CFLAGS) -c -x c - -o /dev/null 2>/dev/null; echo $$?)
    ifneq ($(CC_ALIGNS_64BIT),1)
        $(call TOOLCHAIN_ERROR,The compiler does not align 64 bit types to 8 bytes)
    endif
endif
ifeq ($(ARCH),x86_64)
    ifeq ($(call CC_HAS_COMPILE_FLAG,-fcf-protection=none),1)
        override CFLAGS += \
            -fcf-protection=none
    endif
    # GCC needs this flag for interrupt handlers and Clang below 3.9 has
    # no name for it, where only a long double could reach the x87.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mno-80387),1)
        override CFLAGS += \
            -mno-80387
    endif
    # Older GCCs need this for ms_abi calls. Clang has no such flag.
    ifneq ($(CC_IS_CLANG),1)
        override CFLAGS += \
            -maccumulate-outgoing-args
    endif
endif
ifeq ($(ARCH),aarch64)
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mbranch-protection=none),1)
        override CFLAGS += \
            -mbranch-protection=none
    endif
    # Clang does not take this ABI name.
    ifneq ($(CC_IS_CLANG),1)
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mabi=lp64),1)
            override CFLAGS += \
                -mabi=lp64
        endif
    endif
    # Only the linker can work around Cortex-A53 erratum 843419, so
    # require one that can.
    ifeq ($(call LD_HAS_FLAG,--fix-cortex-a53-843419),1)
        override LDFLAGS += \
            -Wl,--fix-cortex-a53-843419
    else
        $(call TOOLCHAIN_ERROR,The linker cannot work around Cortex-A53 erratum 843419)
    endif
endif
ifeq ($(ARCH),riscv64)
    ifeq ($(call CC_HAS_COMPILE_FLAG,-fcf-protection=none),1)
        override CFLAGS += \
            -fcf-protection=none
    endif
    # Name Zicsr and Zifencei only if the compiler knows them, as older
    # ones have them in the base ISA. The whole compile is checked, as the
    # flag is not always named when an instruction set is rejected.
    override CC_HAS_ZICSR_ZIFENCEI := $(shell ! $(CC) $(CFLAGS) -march=rv64imac_zicsr_zifencei -c -x c /dev/null -o /dev/null 2>/dev/null; echo $$?)
    ifeq ($(CC_HAS_ZICSR_ZIFENCEI),1)
        override CFLAGS += \
            -march=rv64imac_zicsr_zifencei
    else
        override CFLAGS += \
            -march=rv64imac
    endif
    # Clang called this code model "small" before the ISA's own name.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=medlow,-mcode-model),1)
        override CFLAGS += \
            -mcmodel=medlow
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CFLAGS += \
                -mcmodel=small
        endif
    endif
    # The UEFI RISC-V binding forbids relying on unaligned accesses.
    # Compilers without the flag never make them.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mstrict-align),1)
        override CFLAGS += \
            -mstrict-align
    endif
    # Keep linker relaxation away from gp, which nothing sets up. Linkers
    # without the flag only use gp if the script defines __global_pointer$.
    ifeq ($(call LD_HAS_FLAG,--no-relax-gp),1)
        override LDFLAGS += \
            -Wl,--no-relax-gp
    endif
endif
ifeq ($(ARCH),loongarch64)
    # Clang 16 takes the soft float flags but still records the double
    # float ABI, which no linker mixes with soft float objects, so read
    # the ABI out of the ELF header it writes. LTO is turned off for the
    # check, as it would write bitcode with no such header instead.
    ifeq ($(CC_IS_CLANG),1)
        override CC_FLOAT_ABI := $(shell $(CC) $(CFLAGS) -fno-lto -c -x c /dev/null -o - 2>/dev/null | od -A n -t x1 -j 48 -N 1)
        ifeq ($(filter %1,$(CC_FLOAT_ABI)),)
            $(call TOOLCHAIN_ERROR,The compiler does not record the soft float ABI)
        endif
    endif
    # Do not go through the GOT for external symbols. Only GCC is checked,
    # as Clang had its flag before the architecture existed.
    ifeq ($(CC_IS_CLANG),1)
        override CFLAGS += \
            -fdirect-access-external-data
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mdirect-extern-access),1)
            override CFLAGS += \
                -mdirect-extern-access
        else
            $(call TOOLCHAIN_ERROR,The compiler cannot keep external data out of the GOT)
        endif
    endif
    # Clang called this code model "small" before the ISA's own name.
    ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=normal,-mcode-model),1)
        override CFLAGS += \
            -mcmodel=normal
    else
        ifeq ($(call CC_HAS_COMPILE_FLAG,-mcmodel=small,-mcode-model),1)
            override CFLAGS += \
                -mcmodel=small
        endif
    endif
    # Some Clangs do not record the LoongArch ABI in LTO objects, so pass
    # it to LTO if the IR of an empty file does not record it.
    ifeq ($(CC_IS_CLANG),1)
        ifeq ($(CFLAGS_HAS_LTO),1)
            override CC_LTO_HAS_ABI := $(shell ! $(CC) $(CFLAGS) -S -emit-llvm -x c /dev/null -o - 2>/dev/null | grep -q target-abi; echo $$?)

            ifneq ($(CC_LTO_HAS_ABI),1)
                override LDFLAGS += \
                    -Wl,-plugin-opt=-target-abi=lp64s
            endif
        endif
    endif
endif

# Pack relative relocations where the linker can, as RELR tables take a
# fraction of the room. LLD before 15 only knows --pack-dyn-relocs.
ifeq ($(call LD_HAS_Z_FLAG,pack-relative-relocs),1)
    override LDFLAGS += \
        -Wl,-z,pack-relative-relocs
else
    ifeq ($(call LD_HAS_FLAG,--pack-dyn-relocs),1)
        override LDFLAGS += \
            -Wl,--pack-dyn-relocs=relr
    endif
endif

# Tell the compiler as well if it takes the flag, as it otherwise passes
# its own default on to the linker.
ifeq ($(call CC_HAS_LINK_FLAG,-pie),1)
    override LDFLAGS += \
        -pie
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
# named after them. Each record gets its variable as set here, as target
# specific values, like the -fno-lto below, would otherwise reach it
# through the files depending on it.
override VARSFILES := $(addprefix obj-$(ARCH)/,CC OBJCOPY CFLAGS CPPFLAGS LDFLAGS)
ifneq ($(filter $(ARCH),ia32 x86_64),)
override VARSFILES += obj-$(ARCH)/NASMFLAGS
endif
$(foreach f,$(VARSFILES),$(eval $(f): override $(notdir $(f)) := $$($(notdir $(f)))))

# Remake the records that differ, compared here rather than by a recipe run
# every time, so that make can still tell when there is nothing to be done.
override CHANGED_VARSFILES := $(foreach f,$(VARSFILES),$(shell printf '%s\n' '$(subst ','\'',$($(notdir $(f))))' | cmp -s - $(f) 2>/dev/null || echo $(f)))
.PHONY: FORCE
FORCE:
$(CHANGED_VARSFILES): FORCE
$(VARSFILES):
	@mkdir -p "$(dir $@)"
	@printf '%s\n' '$(subst ','\'',$($(notdir $@)))' > $@

# Rule to convert the final ELF executable to a .EFI PE executable.
bin-$(ARCH)/$(OUTPUT).efi: bin-$(ARCH)/$(OUTPUT) GNUmakefile obj-$(ARCH)/OBJCOPY
	mkdir -p "$(dir $@)"
	$(OBJCOPY) -O binary $< $@

# Link rules for the final executable.
bin-$(ARCH)/$(OUTPUT): GNUmakefile obj-$(ARCH)/CC obj-$(ARCH)/CFLAGS obj-$(ARCH)/LDFLAGS picoefi/src/$(ARCH)/link_script.lds $(OBJ)
	mkdir -p "$(dir $@)"
	$(CC) $(CFLAGS) $(LDFLAGS) $(OBJ) -o $@

# The compiler may emit calls to the memory functions and the compiler
# runtime that LTO does not account for, so never build those with LTO.
obj-$(ARCH)/src/memory.c.o obj-$(ARCH)/freestanding-lgrt/src/freestanding-lgrt.c.o: override CFLAGS += -fno-lto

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
obj-$(ARCH)/%.asm.o: %.asm GNUmakefile obj-$(ARCH)/NASMFLAGS
	mkdir -p "$(dir $@)"
	nasm $(NASMFLAGS) -MD $(@:.o=.d) -MP $< -o $@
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

# Remove object files and the final executable.
.PHONY: clean
clean:
	rm -rf bin-$(ARCH) obj-$(ARCH)

# Remove everything built and generated including downloaded dependencies.
.PHONY: distclean
distclean:
	rm -rf bin-* obj-* .deps-obtained .cache compile_commands.json freestanding-c-hdrs freestanding-lgrt picoefi edk2-ovmf-bins edk2-ovmf-bins.tar.gz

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
