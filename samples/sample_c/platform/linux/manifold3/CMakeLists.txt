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

project(dji_sdk_demo_on_manifold3 C)

set(CMAKE_C_FLAGS "-pthread -std=gnu99")
set(CMAKE_CXX_FLAGS "-std=c++11 -pthread")
set(CMAKE_EXE_LINKER_FLAGS "-pthread")
add_definitions(-D_GNU_SOURCE)

if (NOT USE_SYSTEM_ARCH)
    add_definitions(-DSYSTEM_ARCH_LINUX)
endif ()

if (BUILD_TEST_CASES_ON MATCHES TRUE)
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fprofile-arcs -ftest-coverage")
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fprofile-arcs -ftest-coverage")
    set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fprofile-arcs -ftest-coverage -lgcov")
endif ()

set(PACKAGE_NAME payloadsdk)

set(TOOLCHAIN_NAME aarch64-linux-gnu-gcc)
add_definitions(-DPLATFORM_ARCH_aarch64=1)

file(GLOB_RECURSE MODULE_COMMON_SRC ../common/*.c)
file(GLOB_RECURSE MODULE_HAL_SRC hal/*.c)
file(GLOB_RECURSE MODULE_APP_SRC application/*.c)
file(GLOB_RECURSE MODULE_SAMPLE_SRC ../../../module_sample/*.c)

include_directories(../../../module_sample)
include_directories(../common)
include_directories(application)

include_directories(../../../../../psdk_lib/include)
link_directories(../../../../../psdk_lib/lib/${TOOLCHAIN_NAME})
link_libraries(${CMAKE_CURRENT_LIST_DIR}/../../../../../psdk_lib/lib/${TOOLCHAIN_NAME}/lib${PACKAGE_NAME}.a)

if (NOT EXECUTABLE_OUTPUT_PATH)
    set(EXECUTABLE_OUTPUT_PATH ${CMAKE_BINARY_DIR}/bin)
endif ()

add_executable(${PROJECT_NAME}
        ${MODULE_APP_SRC}
        ${MODULE_SAMPLE_SRC}
        ${MODULE_COMMON_SRC}
        ${MODULE_HAL_SRC})

set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../common/3rdparty)

target_link_libraries(${PROJECT_NAME} m dl)

add_custom_command(TARGET ${PROJECT_NAME}
        PRE_LINK COMMAND cmake ..
        WORKING_DIRECTORY ${CMAKE_BINARY_DIR})

# set app.json and build_dpk.sh path
set(JSON_FILE ${CMAKE_CURRENT_SOURCE_DIR}/app_json/app.json)
set(SCRIPT_FILE ${CMAKE_CURRENT_SOURCE_DIR}/../../../../../tools/build_dpk/build_dpk.sh)

# set psdk_libput dpk path
set(OUTPUT_PACKAGE ${CMAKE_BINARY_DIR}/dpk)

find_program(DPKG_EXECUTABLE NAMES dpkg)
if (DPKG_EXECUTABLE)
    set(BUILD_DPK_PACKAGE_DEFAULT ON)
else ()
    set(BUILD_DPK_PACKAGE_DEFAULT OFF)
endif ()
option(BUILD_DPK_PACKAGE "Generate a .dpk package after building" ${BUILD_DPK_PACKAGE_DEFAULT})

# generate .dpk app package
if (BUILD_DPK_PACKAGE)
    if (NOT DPKG_EXECUTABLE)
        message(FATAL_ERROR "BUILD_DPK_PACKAGE is ON, but 'dpkg' was not found in PATH.")
    endif ()

    add_custom_command(TARGET ${PROJECT_NAME}
        POST_BUILD # generate .dpk package after make
        COMMAND bash ${SCRIPT_FILE} -i ${JSON_FILE} -o ${OUTPUT_PACKAGE}
        DEPENDS ${JSON_FILE}
        COMMENT "Running build_dpk.sh, generating .dpk app package from app.json file"
    )
else ()
    message(STATUS "Skipping .dpk package generation because 'dpkg' was not found. Set BUILD_DPK_PACKAGE=ON after installing it.")
endif ()
