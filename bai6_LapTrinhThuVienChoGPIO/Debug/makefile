################################################################################
# Automatically-generated file. Do not edit!
# Toolchain: GNU Tools for STM32 (13.3.rel1)
################################################################################

-include ../makefile.init

RM := rm -rf

# All of the sources participating in the build are defined here
-include sources.mk
-include Startup/subdir.mk
-include Src/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Utilities/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Drivers/STM32F401RE_StdPeriph_Driver/src/subdir.mk
-include SDK_1.0.3_NUCLEO-F401RE/shared/Drivers/CMSIS/Source/subdir.mk
-include objects.mk

ifneq ($(MAKECMDGOALS),clean)
ifneq ($(strip $(S_DEPS)),)
-include $(S_DEPS)
endif
ifneq ($(strip $(S_UPPER_DEPS)),)
-include $(S_UPPER_DEPS)
endif
ifneq ($(strip $(C_DEPS)),)
-include $(C_DEPS)
endif
endif

-include ../makefile.defs

OPTIONAL_TOOL_DEPS := \
$(wildcard ../makefile.defs) \
$(wildcard ../makefile.init) \
$(wildcard ../makefile.targets) \


BUILD_ARTIFACT_NAME := bai6_LapTrinhThuVienChoGPIO
BUILD_ARTIFACT_EXTENSION := elf
BUILD_ARTIFACT_PREFIX :=
BUILD_ARTIFACT := $(BUILD_ARTIFACT_PREFIX)$(BUILD_ARTIFACT_NAME)$(if $(BUILD_ARTIFACT_EXTENSION),.$(BUILD_ARTIFACT_EXTENSION),)

# Add inputs and outputs from these tool invocations to the build variables 
EXECUTABLES += \
bai6_LapTrinhThuVienChoGPIO.elf \

MAP_FILES += \
bai6_LapTrinhThuVienChoGPIO.map \

SIZE_OUTPUT += \
default.size.stdout \

OBJDUMP_LIST += \
bai6_LapTrinhThuVienChoGPIO.list \

OBJCOPY_HEX += \
bai6_LapTrinhThuVienChoGPIO.hex \


# All Target
all: main-build

# Main-build Target
main-build: bai6_LapTrinhThuVienChoGPIO.elf secondary-outputs

# Tool invocations
bai6_LapTrinhThuVienChoGPIO.elf bai6_LapTrinhThuVienChoGPIO.map: $(OBJS) $(USER_OBJS) D:\Hệ\ Thống\ Nhúng\bai6_LapTrinhThuVienChoGPIO\STM32F401RETX_FLASH.ld makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-gcc -o "bai6_LapTrinhThuVienChoGPIO.elf" @"objects.list" $(USER_OBJS) $(LIBS) -mcpu=cortex-m4 -T"D:\Hệ Thống Nhúng\bai6_LapTrinhThuVienChoGPIO\STM32F401RETX_FLASH.ld" --specs=nosys.specs -Wl,-Map="bai6_LapTrinhThuVienChoGPIO.map" -Wl,--gc-sections -static -L"C:\Users\NGAN\Downloads\SDK_1.0.3_NUCLEO-F401RE\lib_stm" -L"C:\Users\NGAN\Downloads\SDK_1.0.3_NUCLEO-F401RE\lib_stm" --specs=nano.specs -mfpu=fpv4-sp-d16 -mfloat-abi=hard -mthumb -Wl,--start-group -lc -lm -Wl,--end-group
	@echo 'Finished building target: $@'
	@echo ' '

default.size.stdout: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-size  $(EXECUTABLES)
	@echo 'Finished building: $@'
	@echo ' '

bai6_LapTrinhThuVienChoGPIO.list: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objdump -h -S $(EXECUTABLES) > "bai6_LapTrinhThuVienChoGPIO.list"
	@echo 'Finished building: $@'
	@echo ' '

bai6_LapTrinhThuVienChoGPIO.hex: $(EXECUTABLES) makefile objects.list $(OPTIONAL_TOOL_DEPS)
	arm-none-eabi-objcopy  -O ihex $(EXECUTABLES) "bai6_LapTrinhThuVienChoGPIO.hex"
	@echo 'Finished building: $@'
	@echo ' '

# Other Targets
clean:
	-$(RM) bai6_LapTrinhThuVienChoGPIO.elf bai6_LapTrinhThuVienChoGPIO.hex bai6_LapTrinhThuVienChoGPIO.list bai6_LapTrinhThuVienChoGPIO.map default.size.stdout
	-@echo ' '

secondary-outputs: $(SIZE_OUTPUT) $(OBJDUMP_LIST) $(OBJCOPY_HEX)

fail-specified-linker-script-missing:
	@echo 'Error: Cannot find the specified linker script. Check the linker settings in the build configuration.'
	@exit 2

warn-no-linker-script-specified:
	@echo 'Warning: No linker script specified. Check the linker settings in the build configuration.'

.PHONY: all clean dependents main-build fail-specified-linker-script-missing warn-no-linker-script-specified

-include ../makefile.targets
