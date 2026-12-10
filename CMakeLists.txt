
cmake_minimum_required(VERSION 3.21)

project(
    AutoShotClickCasting
    VERSION 2.0.1
    LANGUAGES CXX
)

set(ENABLE_SKYRIM_VR OFF)
set(BUILD_TESTS OFF)

add_subdirectory(
    external/CommonLibSSE-NG
    CommonLibNG
    EXCLUDE_FROM_ALL
)

find_path(SIMPLEINI_INCLUDE_DIRS "SimpleIni.h" REQUIRED)

add_library(${PROJECT_NAME} SHARED
    src/main.cpp
    src/ClickCast.cpp
    src/Settings.cpp
)

target_compile_features(${PROJECT_NAME} PRIVATE cxx_std_23)

target_link_libraries(${PROJECT_NAME} PRIVATE CommonLibSSE)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${SIMPLEINI_INCLUDE_DIRS}
)

target_include_directories(${PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/src
)

target_precompile_headers(${PROJECT_NAME} PRIVATE
    "${CMAKE_CURRENT_SOURCE_DIR}/src/PCH.h"
)
