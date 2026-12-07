cmake_minimum_required(VERSION 3.21)

# Use Debug mode if no build type is specified
if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE "Debug")
endif()

project(sdl3-gles3-wasm-single-file-c LANGUAGES C)

# Use C17
set(CMAKE_C_STANDARD 17)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Path to your SDL3 WebAssembly folder
set(SDL3_PATH "C:/libs/sdl3-3.4.22-wasm")

# OFF = normal mode (app.js + app.wasm for web hosting)
# ON  = single-file mode (app.js only, works offline via file:// double-click)
set(WASM_SINGLE_FILE ON)

# Create the executable from src/main.c
add_executable(app src/main.c)
set_target_properties(app PROPERTIES SUFFIX ".js")

# Find SDL3 inside the specified folder
find_package(SDL3 REQUIRED CONFIG
    PATHS "${SDL3_PATH}/lib/cmake/SDL3"
    NO_DEFAULT_PATH
    NO_CMAKE_FIND_ROOT_PATH
)

# Link SDL3 static library
target_link_libraries(app PRIVATE SDL3::SDL3-static)

# Enable WebGL 2.0 (OpenGL ES 3.0) in Emscripten
target_link_options(app PRIVATE -sMIN_WEBGL_VERSION=2 -sMAX_WEBGL_VERSION=2)

# Optimize size in Release mode
if(NOT CMAKE_BUILD_TYPE STREQUAL "Debug")
    target_compile_options(app PRIVATE -Os)
    target_link_options(app PRIVATE -Os)
endif()

# Copy build output to public/js/
if(WASM_SINGLE_FILE)
    target_link_options(app PRIVATE -sSINGLE_FILE=1)

    add_custom_command(TARGET app POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_CURRENT_SOURCE_DIR}/public/js"
        COMMAND ${CMAKE_COMMAND} -E rm -f "${CMAKE_CURRENT_SOURCE_DIR}/public/js/app.wasm"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE_DIR:app>/app.js"
            "${CMAKE_CURRENT_SOURCE_DIR}/public/js/"
    )
else()
    add_custom_command(TARGET app POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "${CMAKE_CURRENT_SOURCE_DIR}/public/js"
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "$<TARGET_FILE_DIR:app>/app.js"
            "$<TARGET_FILE_DIR:app>/app.wasm"
            "${CMAKE_CURRENT_SOURCE_DIR}/public/js/"
    )
endif()
