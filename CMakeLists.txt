cmake_minimum_required(VERSION 3.15)

project(MinecraftLauncher)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/lib")

file(GLOB SRC_FILES "${CMAKE_SOURCE_DIR}/src/*.cpp")

add_library(minecraft STATIC ${SRC_FILES})

target_compile_features(minecraft PUBLIC cxx_std_17)
