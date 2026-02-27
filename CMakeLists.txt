cmake_minimum_required(VERSION 3.13)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.2.0-a4)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================

# Target RP2354 (Pico 2) - must be set before pico_sdk_init()
set(PICO_BOARD pico2 CACHE STRING "Board type")
set(PICO_PLATFORM rp2350 CACHE STRING "Platform type")

# Include SDK init (sets up cross-compilation toolchain) - must be before project()
include(${PICO_SDK_PATH}/pico_sdk_init.cmake)

project(vectorflux_review C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)

# Initialize the SDK
pico_sdk_init()

# ============================================================================
# MAIN FIRMWARE BUILD (vectorflux_review)
# ============================================================================

# Include directories
include_directories(
    ${CMAKE_CURRENT_LIST_DIR}/include
    ${CMAKE_CURRENT_LIST_DIR}/include/drivers
    ${CMAKE_CURRENT_LIST_DIR}/include/hal
    ${CMAKE_CURRENT_LIST_DIR}/include/config
    ${CMAKE_CURRENT_LIST_DIR}/include/core
    ${CMAKE_CURRENT_LIST_DIR}/include/app
    ${CMAKE_CURRENT_LIST_DIR}/include/fusion
    ${CMAKE_CURRENT_LIST_DIR}/include/debug
    ${CMAKE_CURRENT_LIST_DIR}/src
)

# Source files
set(CORE_SOURCES
    src/core/core0_main.c
    src/core/core1_main.c
    src/core/shared_data.c
    src/core/state_machine.c
    src/core/redundancy.c
    src/core/imu_manager.c
    src/core/sensor_acquisition.c
    src/core/core0_state.c
    src/core/core0_helpers.c
    src/core/core1_state.c
    src/core/core1_init.c
    src/core/sensor_init.c
    src/core/sensor_processing.c
)

set(APP_SOURCES
    src/app/trigger_logic.c
    src/app/trigger_veto.c
    src/app/config_manager.c
    src/app/data_logger.c
    src/app/trigger_evaluator.c
)

set(FUSION_SOURCES
    src/fusion/velocity_3d.c
    src/fusion/range_ekf.c
    src/fusion/ekf_diagnostics.c
    src/fusion/ekf_measurements.c
    src/fusion/sensor_validator.c
    src/fusion/innovation_gate.c
    src/fusion/fusion_pipeline.c
    src/fusion/state_estimator.c
)

set(DRIVER_SOURCES
    src/drivers/ism6hg256x.c
    src/drivers/baro_bmp581.c
    src/drivers/flash_internal.c
    src/drivers/tfmini_driver.c
    src/drivers/ws2812.c
    src/drivers/neopixel_status.c
    src/drivers/i2c_switch_pca9546a.c
    src/drivers/flash_w25q128jv.c
)

set(HAL_SOURCES
    src/hal/rp2350/hal_i2c_rp2350.c
    src/hal/rp2350/hal_uart_rp2350.c
    src/hal/rp2350/hal_spi_rp2350.c
    src/hal/rp2350/hal_gpio_rp2350.c
    src/hal/rp2350/hal_time_rp2350.c
    src/hal/rp2350/hal_mutex_rp2350.c
    src/hal/telemetry.c
    src/hal/rp2350/hardware_init.c
    src/hal/telemetry_manager.c
)

set(DEBUG_SOURCES
    src/debug/debug.c
)

set(ALL_SOURCES
    ${CORE_SOURCES}
    ${APP_SOURCES}
    ${FUSION_SOURCES}
    ${DRIVER_SOURCES}
    ${HAL_SOURCES}
    ${DEBUG_SOURCES}
)

add_executable(vectorflux_review ${ALL_SOURCES})

pico_generate_pio_header(vectorflux_review ${CMAKE_CURRENT_LIST_DIR}/src/drivers/ws2812.pio)

target_link_libraries(vectorflux_review
    pico_stdlib
    hardware_i2c
    hardware_uart
    hardware_gpio
    hardware_spi
    hardware_pio
    hardware_dma
    hardware_timer
    pico_multicore
    pico_flash
    pico_sync
)

pico_enable_stdio_usb(vectorflux_review 1)
pico_enable_stdio_uart(vectorflux_review 0)
pico_add_extra_outputs(vectorflux_review)

target_compile_definitions(vectorflux_review PRIVATE
    PICO_FLASH_SIZE_BYTES=2097152  # RP2354 internal flash: 2 MB
    PICO_CORE1_STACK_SIZE=0x1000
)

target_compile_options(vectorflux_review PRIVATE
    -Wall
    -Wextra
    -Wno-unused-parameter
)
