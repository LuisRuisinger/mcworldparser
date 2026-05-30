cmake_minimum_required(VERSION 3.20)

project(mcworldparser
        VERSION 0.1.0
        LANGUAGES C CXX
)

option(MCWORLDPARSER_BUILD_TESTS "Build mcworldparser tests" OFF)

include(FetchContent)

# --------------------------------------------------------------------------------------------------
# Dependencies
# --------------------------------------------------------------------------------------------------

FetchContent_Declare(
        enkimi
        GIT_REPOSITORY https://github.com/dougbinks/enkiMI.git
        GIT_TAG master

        # enkiMI does not provide the CMake target shape we want here
        # this prevents FetchContent_MakeAvailable() from trying to add
        # enkiMI as a normal CMake subproject
        SOURCE_SUBDIR cmake-does-not-exist
)

FetchContent_Declare(
        result
        GIT_REPOSITORY https://github.com/LuisRuisinger/result.git
        GIT_TAG v0.1.0
)

FetchContent_MakeAvailable(enkimi result)

# --------------------------------------------------------------------------------------------------
# enkiMI wrapper target
# --------------------------------------------------------------------------------------------------

file(GLOB ENKIMI_SOURCES CONFIGURE_DEPENDS
        "${enkimi_SOURCE_DIR}/src/*.c"
)

if(NOT ENKIMI_SOURCES)
    message(FATAL_ERROR "No enkiMI sources found in: ${enkimi_SOURCE_DIR}/src")
endif()

add_library(mcworldparser_enkimi STATIC
        ${ENKIMI_SOURCES}
)

target_include_directories(mcworldparser_enkimi
        PUBLIC
        "${enkimi_SOURCE_DIR}/src"
)

target_compile_options(mcworldparser_enkimi
        PRIVATE
        $<$<C_COMPILER_ID:MSVC>:/W4>
        $<$<NOT:$<C_COMPILER_ID:MSVC>>:-Wall -Wextra -Wpedantic>
)

# --------------------------------------------------------------------------------------------------
# mcworldparser
# --------------------------------------------------------------------------------------------------

file(GLOB_RECURSE MCWORLDPARSER_HEADERS CONFIGURE_DEPENDS
        "${CMAKE_CURRENT_SOURCE_DIR}/include/*.hpp"
        "${CMAKE_CURRENT_SOURCE_DIR}/include/*.h"
)

file(GLOB_RECURSE MCWORLDPARSER_SOURCES CONFIGURE_DEPENDS
        "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
        "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c"
)

add_library(mcworldparser
        ${MCWORLDPARSER_HEADERS}
        ${MCWORLDPARSER_SOURCES}
)

add_library(lsr::mcworldparser ALIAS mcworldparser)

target_compile_features(mcworldparser
        PUBLIC
        cxx_std_20
)

target_include_directories(mcworldparser
        PUBLIC
        "$<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>"
        "$<INSTALL_INTERFACE:include>"
)

target_link_libraries(mcworldparser
        PUBLIC
        lsr::result
        PRIVATE
        mcworldparser_enkimi
)

target_compile_options(mcworldparser
        PRIVATE
        $<$<CXX_COMPILER_ID:MSVC>:/W4>
        $<$<NOT:$<CXX_COMPILER_ID:MSVC>>:-Wall -Wextra -Wpedantic>
)

# --------------------------------------------------------------------------------------------------
# tests
# --------------------------------------------------------------------------------------------------

if(MCWORLDPARSER_BUILD_TESTS)
    enable_testing()
    add_subdirectory(tests)
endif()