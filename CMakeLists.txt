cmake_minimum_required(VERSION 3.20)
project(energy_monitor C)

set(CMAKE_C_STANDARD 11)

include_directories(include)

add_executable(energy_monitor
    src/main.c
    src/utils/logger.c
    src/utils/config.c
    src/utils/timer.c
)

# Librerías nativas de Windows necesarias
target_link_libraries(energy_monitor
    pdh        # Performance Data Helper (CPU metrics)
    wbemuuid   # WMI (sensores via COM)
)