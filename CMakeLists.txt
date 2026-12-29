cmake_minimum_required(VERSION 3.16)

project(raster LANGUAGES C VERSION 0.1.0)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

find_package(SDL3 REQUIRED)

add_library(raster src/framebuffer.c src/pipeline.c src/gmath.c)
target_include_directories(raster PUBLIC include)
target_link_libraries(raster PRIVATE m)

add_executable(demo src/main.c)
target_link_libraries(demo PRIVATE SDL3 raster)
