cmake_minimum_required(VERSION 4.0)
project(c_3d_model_viewer C)

set(CMAKE_C_STANDARD 23)

file(GLOB_RECURSE SRC CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.c")

add_executable(${PROJECT_NAME}
        ${SRC}
        main.c
)

target_include_directories(${PROJECT_NAME} PRIVATE
        ${CMAKE_CURRENT_SOURCE_DIR}/vendor/sokol
)

