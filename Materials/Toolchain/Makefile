# korak 4: šablonska pravila
PREFIX  := riscv64-unknown-elf-
CC      := $(PREFIX)gcc
LD      := $(PREFIX)ld
SIZE    := $(PREFIX)size
BUILD   := build
ARCH    := -march=rv32im_zicsr -mabi=ilp32
CFLAGS  := $(ARCH) -O0 -Wall -Iuart
ASFLAGS := $(ARCH)
LDFLAGS := -m elf32lriscv -T linker.ld --no-relax -Map=$(BUILD)/app.map
OBJS    := $(BUILD)/startup.o $(BUILD)/main.o $(BUILD)/uart/uart.o

all: $(BUILD)/app.elf

$(BUILD)/app.elf: $(OBJS) linker.ld
	$(LD) $(LDFLAGS) $(OBJS) -o $@
	$(SIZE) $@

$(BUILD)/%.o: %.c
	mkdir -p $(dir $@)
	$(CC) $(CFLAGS) -c $< -o $@

$(BUILD)/%.o: %.s
	mkdir -p $(dir $@)
	$(CC) $(ASFLAGS) -c $< -o $@

$(BUILD)/main.o $(BUILD)/uart/uart.o: uart/uart.h

clean:
	rm -rf $(BUILD)

.PHONY: all clean
