cmake_minimum_required(VERSION 3.8) # Minimum needed for some features, adjust if necessary
project(stella_vslam_examples LANGUAGES CXX C)

# Set C++ standard if needed (usually inherited from stella_vslam if built together,
# but good practice to set explicitly if built separately)
set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Set output directory for executables globally
if(NOT CMAKE_RUNTIME_OUTPUT_DIRECTORY)
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin) # Output to build/bin
endif()

# ----- Find dependencies -----
find_package(CURL REQUIRED)
# find_package(Ceres REQUIRED)
include_directories(/usr/local/cuda/include)
link_directories(/usr/local/cuda/lib64)

# Find the installed stella_vslam library
# You might need to provide a hint via CMAKE_PREFIX_PATH when running cmake
# e.g., cmake .. -DCMAKE_PREFIX_PATH="/usr/local"
find_package(stella_vslam REQUIRED)
message(STATUS "Found stella_vslam: ${stella_vslam_INCLUDE_DIRS}") # stella_vslam should export its include dirs

# Find OpenCV (needed by examples directly)
find_package(OpenCV REQUIRED COMPONENTS core imgproc highgui imgcodecs videoio)
message(STATUS "Found OpenCV for examples: ${OpenCV_INCLUDE_DIRS}")

# --- Find ONNX Runtime (Using specified path) ---
set(ONNXRUNTIME_VERSION "1.20.0") # Or your desired version
set(ONNXRUNTIME_BASE_PATH "/data/sahil/slam/new_slam/onnxruntime-linux-x64-gpu-${ONNXRUNTIME_VERSION}")
# You could also make ONNXRUNTIME_BASE_PATH a CACHE variable if you want it overrideable
# set(ONNXRUNTIME_BASE_PATH "/path/to/default/onnxruntime" CACHE PATH "Path to ONNX Runtime install directory")

message(STATUS "Attempting to use specified ONNX Runtime base path: ${ONNXRUNTIME_BASE_PATH}")

# Find ONNX Runtime Include Directory
find_path(ONNXRuntime_INCLUDE_DIRS
          NAMES onnxruntime_cxx_api.h onnxruntime_c_api.h # Headers needed by stella_vslam's public headers
          HINTS ${ONNXRUNTIME_BASE_PATH}                # Prioritize the specified base path
                ENV ONNXRUNTIME_ROOT                    # Fallback to environment variable if needed
          PATH_SUFFIXES include include/onnxruntime/core/session # Common locations
          DOC "Path to ONNX Runtime include directory (needed by examples via stella_vslam headers)"
          REQUIRED)

if(ONNXRuntime_INCLUDE_DIRS)
    message(STATUS "Found ONNX Runtime includes for examples: ${ONNXRuntime_INCLUDE_DIRS}")
    # Add the include directory globally for all example targets
    include_directories(${ONNXRuntime_INCLUDE_DIRS})
else()
    # find_path with REQUIRED already triggered an error if not found
    message(FATAL_ERROR "Could not find ONNX Runtime include directory. Check ONNXRUNTIME_BASE_PATH or set ONNXRUNTIME_ROOT environment variable.")
endif()

# Find ONNX Runtime Library
# For the official CPU/GPU builds, it's usually libonnxruntime.so
find_library(ONNXRuntime_LIBRARY
             NAMES onnxruntime # Common name, CMake will add lib prefix and .so/.dylib/.lib suffix
             HINTS ${ONNXRUNTIME_BASE_PATH}
                   ENV ONNXRUNTIME_ROOT
             PATH_SUFFIXES lib lib64 # Common library subdirectories
             DOC "Path to ONNX Runtime library"
             REQUIRED)

if(ONNXRuntime_LIBRARY)
    message(STATUS "Found ONNX Runtime library for examples: ${ONNXRuntime_LIBRARY}")
else()
    message(FATAL_ERROR "Could not find ONNX Runtime library. Check ONNXRUNTIME_BASE_PATH or set ONNXRUNTIME_ROOT environment variable.")
endif()
# --- End ONNX Runtime Find ---


# Find Bundled/Local dependencies for examples
set(filesystem_INCLUDE_DIR ${PROJECT_SOURCE_DIR}/3rd/filesystem/include)
set(popl_INCLUDE_DIR ${PROJECT_SOURCE_DIR}/3rd/popl/include)
# Assuming spdlog is also needed directly by examples, otherwise remove
set(spdlog_INCLUDE_DIR ${PROJECT_SOURCE_DIR}/3rd/spdlog/include)

# Stack trace logger (Optional)
option(USE_STACK_TRACE_LOGGER "Enable automatic stack trace logger of backward-cpp" OFF)
if(USE_STACK_TRACE_LOGGER)
    find_package(Backward REQUIRED) # Assumes Backward installs CMake config or FindBackward.cmake exists
    message(STATUS "Stack trace logger: ENABLED")
else()
    message(STATUS "Stack trace logger: DISABLED")
endif()

# Google Perf Tools (Optional)
option(USE_GOOGLE_PERFTOOLS "Enable profiler of google-perftools" OFF)
if(USE_GOOGLE_PERFTOOLS)
    find_package(Gperftools REQUIRED) # Assumes Gperftools installs CMake config or FindGperftools.cmake exists
    # Note: GPERFTOOLS_INCLUDE_DIRS will be added per-target if enabled
    message(STATUS "Google Perftools: ENABLED")
else()
    message(STATUS "Google Perftools: DISABLED")
endif()

# ----- Check for Viewers -----

find_package(pangolin_viewer QUIET) # Check if the viewer lib (built separately) can be found
if(pangolin_viewer_FOUND)
    message(STATUS "Viewer for examples: PangolinViewer FOUND")
else()
    message(STATUS "Viewer for examples: PangolinViewer NOT FOUND")
endif()
find_package(socket_publisher QUIET) # Check if the publisher lib (built separately) can be found
if(socket_publisher_FOUND)
    message(STATUS "Viewer for examples: SocketPublisher FOUND")
else()
    message(STATUS "Viewer for examples: SocketPublisher NOT FOUND")
endif()

# ----- Build example executables -----

set(EXECUTABLE_TARGETS "") # Initialize list

add_executable(run_camera_slam src/run_camera_slam.cc)
list(APPEND EXECUTABLE_TARGETS run_camera_slam)

add_executable(run_image_slam src/run_image_slam.cc src/util/image_util.cc)
list(APPEND EXECUTABLE_TARGETS run_image_slam)

add_executable(run_video_slam src/run_video_slam.cc)
list(APPEND EXECUTABLE_TARGETS run_video_slam)

add_executable(run_euroc_slam src/run_euroc_slam.cc src/util/euroc_util.cc)
list(APPEND EXECUTABLE_TARGETS run_euroc_slam)

add_executable(run_kitti_slam src/run_kitti_slam.cc src/util/kitti_util.cc)
list(APPEND EXECUTABLE_TARGETS run_kitti_slam)

add_executable(run_tum_rgbd_slam src/run_tum_rgbd_slam.cc src/util/tum_rgbd_util.cc)
list(APPEND EXECUTABLE_TARGETS run_tum_rgbd_slam)

add_executable(run_loop_closure src/run_loop_closure.cc)
list(APPEND EXECUTABLE_TARGETS run_loop_closure)

# Loop through all defined example targets to set properties and link libraries
foreach(EXECUTABLE_TARGET IN LISTS EXECUTABLE_TARGETS)
    # RUNTIME_OUTPUT_DIRECTORY is now set globally

    # --- Link common libraries needed by all examples ---
    target_link_libraries(${EXECUTABLE_TARGET}
                          PRIVATE
                          stella_vslam::stella_vslam 
                          cudart# Link against the imported stella_vslam target
                          ${OpenCV_LIBS}             # Link against OpenCV libs found earlier
                          ${CURL_LIBRARIES}
                          ${ONNXRuntime_LIBRARY}     # Link against the found ONNX Runtime library
                          )

    # --- Include directories for 3rd party libs used directly by examples ---
    target_include_directories(${EXECUTABLE_TARGET}
                               PRIVATE
                               $<BUILD_INTERFACE:${popl_INCLUDE_DIR}>
                               $<BUILD_INTERFACE:${filesystem_INCLUDE_DIR}>
                               $<BUILD_INTERFACE:${spdlog_INCLUDE_DIR}> # Include spdlog if examples use it directly
                              )

    # --- Conditionally link viewers ---
    if(pangolin_viewer_FOUND)
        target_compile_definitions(${EXECUTABLE_TARGET} PRIVATE HAVE_PANGOLIN_VIEWER)
        target_link_libraries(${EXECUTABLE_TARGET} PRIVATE pangolin_viewer::pangolin_viewer) # Link against imported target
    endif()
    if(socket_publisher_FOUND)
        target_compile_definitions(${EXECUTABLE_TARGET} PRIVATE HAVE_SOCKET_PUBLISHER)
        target_link_libraries(${EXECUTABLE_TARGET} PRIVATE socket_publisher::socket_publisher) # Link against imported target
    endif()

    # --- Conditionally link stack trace logger ---
    if(USE_STACK_TRACE_LOGGER AND Backward_FOUND) # Check if found
        target_compile_definitions(${EXECUTABLE_TARGET} PRIVATE USE_STACK_TRACE_LOGGER)
        target_link_libraries(${EXECUTABLE_TARGET} PRIVATE Backward::Backward) # Link against imported target
    endif()

    # --- Conditionally link google-perftools ---
    if(USE_GOOGLE_PERFTOOLS AND Gperftools_FOUND) # Check if found
        target_compile_definitions(${EXECUTABLE_TARGET} PRIVATE USE_GOOGLE_PERFTOOLS)
        if(GPERFTOOLS_INCLUDE_DIRS) # Gperftools might not have include dirs if it's just a linker flag for tcmalloc
            target_include_directories(${EXECUTABLE_TARGET} PRIVATE ${GPERFTOOLS_INCLUDE_DIRS})
        endif()
        target_link_libraries(${EXECUTABLE_TARGET} PRIVATE ${GPERFTOOLS_LIBRARIES}) # Link against variable
    endif()

    # --- ONNX Runtime includes are already added globally via include_directories() ---
    # No need to add per-target here if already global and all targets need it.

endforeach()

# Optional: Install examples
# install(TARGETS ${EXECUTABLE_TARGETS} RUNTIME DESTINATION bin)