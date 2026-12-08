cmake_minimum_required(VERSION 3.8)

# Name of the project
project(ahb_simple_manager)

# Endianness options
set(BUS_ENDIANNESS_ARGS "")
set(BUS_ENDIANNESS_ALLOWED BUS_ENDIANNESS_BE8 BUS_ENDIANNESS_BE32 BUS_ENDIANNESS_LE)

if (BUS_ENDIANNESS)
  if(NOT BUS_ENDIANNESS IN_LIST BUS_ENDIANNESS_ALLOWED)
    message(FATAL_ERROR
      "Invalid BUS_ENDIANNESS=${BUS_ENDIANNESS}. Allowed: ${BUS_ENDIANNESS_ALLOWED}"
    )
  endif()
  message(STATUS "Using endianness macro ${BUS_ENDIANNESS}")
  if(NOT BUS_ENDIANNESS STREQUAL "BUS_ENDIANNESS_LE")
    # Default behaviour is little-endian
    list(APPEND BUS_ENDIANNESS_ARGS -D${BUS_ENDIANNESS})
  endif()
elseif()
  message(STATUS "No endianness macro defined, assuming BUS_ENDIANNESS_LE")
endif()

# Verilog file containing the simulation top module
set(SIM_TOP sim)
set(SIM_TOP_FILE sim.sv)
set(SIM_FILES ahb_manager_synth.sv)

# Verilator variables
set(VERILATOR_CSOURCES ../../cpp/sim_main_dpi.cpp)
set(VERILATOR_ARGS -Wno-WIDTH -Wno-CASEINCOMPLETE --timing --assert ${BUS_ENDIANNESS_ARGS})

# Questa variables
set(QUESTA_ARGS "")
set(QUESTA_OPTIMIZATION_ARGS -floatparameters+ReceiverPort+SenderPort+Address)

# CMake file doing the hard job
include(../../cmake/build-cosimulation.cmake)
