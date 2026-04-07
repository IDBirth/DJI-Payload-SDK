cmake_minimum_required(VERSION 3.10)

if (CMAKE_HOST_SYSTEM_NAME STREQUAL "Linux" AND CMAKE_HOST_SYSTEM_PROCESSOR MATCHES "^(aarch64|arm64)$")
    set(MANIFOLD3_C_COMPILER_CANDIDATES gcc)
    set(MANIFOLD3_CXX_COMPILER_CANDIDATES g++)
else ()
    set(MANIFOLD3_C_COMPILER_CANDIDATES aarch64-linux-gnu-gcc)
    set(MANIFOLD3_CXX_COMPILER_CANDIDATES aarch64-linux-gnu-g++)
endif ()

if (NOT DEFINED CMAKE_C_COMPILER)
    find_program(MANIFOLD3_C_COMPILER NAMES ${MANIFOLD3_C_COMPILER_CANDIDATES})
    if (NOT MANIFOLD3_C_COMPILER)
        message(FATAL_ERROR
                "Missing a Linux AArch64 C compiler. "
                "Set CMAKE_C_COMPILER or CC to a valid toolchain, or build on a Linux AArch64 host such as Manifold 3.")
    endif ()
    set(CMAKE_C_COMPILER "${MANIFOLD3_C_COMPILER}" CACHE FILEPATH "C compiler" FORCE)
endif ()

if (NOT DEFINED CMAKE_CXX_COMPILER)
    find_program(MANIFOLD3_CXX_COMPILER NAMES ${MANIFOLD3_CXX_COMPILER_CANDIDATES})
    if (NOT MANIFOLD3_CXX_COMPILER)
        message(FATAL_ERROR
                "Missing a Linux AArch64 C++ compiler. "
                "Set CMAKE_CXX_COMPILER or CXX to a valid toolchain, or build on a Linux AArch64 host such as Manifold 3.")
    endif ()
    set(CMAKE_CXX_COMPILER "${MANIFOLD3_CXX_COMPILER}" CACHE FILEPATH "C++ compiler" FORCE)
endif ()

project(dji_sdk_demo_on_manifold3_cxx C CXX)

set(CMAKE_C_FLAGS "-pthread -std=gnu99")
set(CMAKE_CXX_FLAGS "-std=c++11 -pthread")
set(CMAKE_EXE_LINKER_FLAGS "-pthread")
add_definitions(-D_GNU_SOURCE)

if (BUILD_TEST_CASES_ON MATCHES TRUE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-coverage -Wno-deprecated-declarations")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fprofile-arcs -ftest-coverage")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fprofile-arcs -ftest-coverage -lgcov")
endif ()

include_directories(../../../module_sample)
include_directories(../../../../sample_c/module_sample)
include_directories(../common)
include_directories(../manifold3/application)
include_directories(${CMAKE_CURRENT_LIST_DIR}/../../../../../psdk_lib/include)

file(GLOB_RECURSE MODULE_SAMPLE_SRC
        ../../../module_sample/liveview/*.c*
        ../../../module_sample/camera_manager/*.c*
        ../../../module_sample/hms_manager/*.c*
        ../../../module_sample/perception/*.c*
        ../../../module_sample/gimbal/*.c*
        ../../../module_sample/flight_controller/*.c*
        ../../../module_sample/hms_manager/*.c*
        ../../../module_sample/widget_manager/*.c*
        ../../../module_sample/positioning/*.c*
        ../../../../sample_c/module_sample/*.c
        )
file(GLOB_RECURSE MODULE_COMMON_SRC ../common/*.c*)
file(GLOB_RECURSE MODULE_HAL_SRC hal/*.c*)
file(GLOB_RECURSE MODULE_APP_SRC application/*.c*)

set(TOOLCHAIN_NAME aarch64-linux-gnu-gcc)
add_definitions(-DPLATFORM_ARCH_AARCH64=1)
add_definitions(-DSYSTEM_ARCH_LINUX=1)

set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../common/3rdparty)

link_directories(${CMAKE_CURRENT_LIST_DIR}/../../../../../psdk_lib/lib/${TOOLCHAIN_NAME})
link_libraries(${CMAKE_CURRENT_LIST_DIR}/../../../../../psdk_lib/lib/${TOOLCHAIN_NAME}/libpayloadsdk.a -lstdc++)

add_executable(${PROJECT_NAME}
        ${MODULE_APP_SRC}
        ${MODULE_SAMPLE_SRC}
        ${MODULE_COMMON_SRC}
        ${MODULE_HAL_SRC})

include_directories(${CMAKE_CURRENT_LIST_DIR}/../../../../../psdk_lib/include)

# Try to see if user has OpenCV installed
# if yes, default callback will display the image
if (BUILD_CROSS_COMPILE MATCHES TRUE)
    find_package(OpenCV QUIET)
    if (OpenCV_FOUND)
        message("\n${PROJECT_NAME}...")
        message(STATUS "Found OpenCV installed in the system, will use it to display image in AdvancedSensing APIs")
        message(STATUS " - Includes: ${OpenCV_INCLUDE_DIRS}")
        message(STATUS " - Libraries: ${OpenCV_LIBRARIES}")
        add_definitions(-DOPEN_CV_INSTALLED)
        find_package(PkgConfig REQUIRED)
        pkg_check_modules(GTK2 REQUIRED gtk+-2.0)
        get_filename_component(OPENCV_LIBRARY_DIR "${OpenCV_DIR}/../.." ABSOLUTE)
        set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -L${OPENCV_LIBRARY_DIR} -L/usr/lib/aarch64-linux-gnu -L/lib/aarch64-linux-gnu")
        target_include_directories(${PROJECT_NAME} PRIVATE ${OpenCV_INCLUDE_DIRS})
        target_include_directories(${PROJECT_NAME} PRIVATE ${GTK2_INCLUDE_DIRS})
        target_link_libraries(${PROJECT_NAME} ${OpenCV_LIBS})
        target_link_libraries(${PROJECT_NAME} ${GTK2_LIBRARIES})
    else ()
        message(STATUS "Did not find OpenCV in the system, image data is inside RecvContainer as raw data")
    endif ()

    find_package(FFMPEG REQUIRED)
    if (FFMPEG_FOUND)
        message(STATUS "Found FFMPEG installed in the system")
        message(STATUS " - Includes: ${FFMPEG_INCLUDE_DIR}")
        message(STATUS " - Libraries: ${FFMPEG_LIBRARIES}")

        EXECUTE_PROCESS(COMMAND ffmpeg -version
                OUTPUT_VARIABLE ffmpeg_version_output
                OUTPUT_STRIP_TRAILING_WHITESPACE
                )
        string(REGEX MATCH "version.*Copyright" ffmpeg_version_line ${ffmpeg_version_output})
        string(REGEX MATCH " .* " ffmpeg_version ${ffmpeg_version_line})
        string(REGEX MATCH "^ 5.*$" ffmpeg_major_version ${ffmpeg_version})

        if (HEAD${ffmpeg_major_version} STREQUAL "HEAD")
            message(STATUS " - Version: ${ffmpeg_version}")
        else ()
            message(FATAL_ERROR " - Not support FFMPEG version: ${ffmpeg_major_version}, please install 4.x.x instead.")
        endif ()

        target_link_libraries(${PROJECT_NAME} ${FFMPEG_LIBRARIES})
        include_directories(${FFMPEG_INCLUDE_DIR})
        add_definitions(-DFFMPEG_INSTALLED)
    else ()
        message(STATUS "Cannot Find FFMPEG")
endif (FFMPEG_FOUND)

endif()

if (NOT EXECUTABLE_OUTPUT_PATH)
    set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR}/bin)
endif()

target_include_directories(${PROJECT_NAME} PRIVATE ${OpenCV_INCLUDE_DIRS})

if (OpenCV_FOUND)
    target_link_libraries(${PROJECT_NAME} ${OpenCV_LIBS})
endif()

target_link_libraries(${PROJECT_NAME} m)
target_link_libraries(${PROJECT_NAME} dl)
