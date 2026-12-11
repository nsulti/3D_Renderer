cmake_minimum_required(VERSION 3.15)
project(3D_renderer LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)

add_library(imgui STATIC
    dependencies/imgui/imgui.cpp
    dependencies/imgui/imgui_draw.cpp
    dependencies/imgui/imgui_tables.cpp
    dependencies/imgui/imgui_widgets.cpp
)


target_include_directories(imgui PUBLIC
    dependencies
    dependencies/imgui
)

add_subdirectory(dependencies/minifb)

add_executable(
    3D_renderer
    src/3D_renderer.cpp
    dependencies/tinyfiledialogs.c
)

target_include_directories(3D_renderer PRIVATE dependencies)

target_compile_options(3D_renderer PRIVATE -O3 -march=native -ffast-math -Wno-deprecated-declarations)

find_package(OpenMP)
if(OpenMP_CXX_FOUND)
  target_link_libraries(3D_renderer PRIVATE OpenMP::OpenMP_CXX)
endif()

target_link_libraries(3D_renderer PRIVATE
    minifb
    imgui
)

if (WIN32)
  target_link_libraries(3D_renderer PRIVATE comdlg32 ole32)
endif()

add_custom_command(TARGET 3D_renderer POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy $<TARGET_FILE:3D_renderer> ${CMAKE_SOURCE_DIR}
)
