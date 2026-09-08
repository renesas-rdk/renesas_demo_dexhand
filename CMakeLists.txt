cmake_minimum_required(VERSION 3.8)
project(renesas_demo_dexhand)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# Product selection
if(NOT DEFINED PRODUCT AND DEFINED ENV{PRODUCT})
  set(PRODUCT "$ENV{PRODUCT}")
endif()

string(TOUPPER "${PRODUCT}" _product)
if(_product STREQUAL "V4H")
  set(DEXHAND_PLATFORM "rcar")
elseif(_product STREQUAL "V2H")
  set(DEXHAND_PLATFORM "rzv")
elseif(_product STREQUAL "")
  message(FATAL_ERROR
    "PRODUCT is not set. Set it to V2H or V4H (environment variable, or "
    "-DPRODUCT=... on the CMake command line).")
else()
  message(FATAL_ERROR "Unknown PRODUCT '${PRODUCT}'. Expected V2H or V4H.")
endif()
message(STATUS "${PROJECT_NAME}: PRODUCT=${_product} -> platform '${DEXHAND_PLATFORM}'")

# find dependencies
find_package(ament_cmake REQUIRED)

# The three demo launch files exist once per platform: the RZ/V copy keeps the
# plain name, the R-Car copy carries the _rcar suffix. Only the set matching
# PRODUCT is installed. The gesture_to_* launch files drive the hand from a
# pre-recorded gesture and run identically on both platforms.
set(DEXHAND_LAUNCH_V2H
  demo_inspire_rh56_hand.launch.py
  demo_inspire_rh56e2_hand.launch.py
  demo_inspire_rh56e2_hand_r365.launch.py
  demo_ruiyan_rh2_hand.launch.py
)
set(DEXHAND_LAUNCH_V4H
  demo_inspire_rh56_hand_rcar.launch.py
  demo_inspire_rh56e2_hand_rcar.launch.py
  demo_ruiyan_rh2_hand_rcar.launch.py
)

if(DEXHAND_PLATFORM STREQUAL "rcar")
  set(_dexhand_launch_selected ${DEXHAND_LAUNCH_V4H})
else()
  set(_dexhand_launch_selected ${DEXHAND_LAUNCH_V2H})
endif()

# Install the platform-neutral launch files, then the selected platform set.
install(DIRECTORY
  launch
  DESTINATION share/${PROJECT_NAME}/
  PATTERN "demo_*.launch.py" EXCLUDE
)

foreach(_launch_file ${_dexhand_launch_selected})
  install(FILES launch/${_launch_file}
    DESTINATION share/${PROJECT_NAME}/launch
  )
endforeach()

# Install config files
install(DIRECTORY
  config
  DESTINATION share/${PROJECT_NAME}/
)

ament_package()
