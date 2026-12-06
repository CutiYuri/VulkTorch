cmake_minimum_required(VERSION 3.24)

project(LinearAlgebra
    VERSION 0.1.0
    DESCRIPTION "A C++ linear algebra library with Vulkan compute support"
    LANGUAGES CXX
)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

find_package(Vulkan REQUIRED)

message(STATUS "Vulkan found: ${Vulkan_VERSION}")
message(STATUS "Vulkan include directory: ${Vulkan_INCLUDE_DIRS}")

file(GLOB_RECURSE LINEAR_ALGEBRA_SOURCES CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cc"
)

if(LINEAR_ALGEBRA_SOURCES)
    add_library(linear_algebra STATIC ${LINEAR_ALGEBRA_SOURCES})

    target_include_directories(linear_algebra
        PUBLIC
            "${CMAKE_CURRENT_SOURCE_DIR}/include"
    )

    target_link_libraries(linear_algebra
        PUBLIC
            Vulkan::Vulkan
    )

    target_compile_features(linear_algebra PUBLIC cxx_std_20)
else()
    add_library(linear_algebra INTERFACE)

    target_include_directories(linear_algebra
        INTERFACE
            "${CMAKE_CURRENT_SOURCE_DIR}/include"
    )

    target_link_libraries(linear_algebra
        INTERFACE
            Vulkan::Vulkan
    )

    target_compile_features(linear_algebra INTERFACE cxx_std_20)

    message(STATUS "No C++ source files found under src/; creating a header-only target for now.")
endif()

find_program(VULKAN_GLSLC
    NAMES glslc
    HINTS
        "$ENV{VULKAN_SDK}/Bin"
        "$ENV{VULKAN_SDK}/bin"
)

file(GLOB_RECURSE COMPUTE_SHADERS CONFIGURE_DEPENDS
    "${CMAKE_CURRENT_SOURCE_DIR}/shaders/*.comp"
)

if(VULKAN_GLSLC)
    message(STATUS "GLSL compiler found: ${VULKAN_GLSLC}")

    set(COMPILED_SHADER_OUTPUTS)

    foreach(SHADER ${COMPUTE_SHADERS})
        file(RELATIVE_PATH SHADER_RELATIVE_PATH
            "${CMAKE_CURRENT_SOURCE_DIR}/shaders"
            "${SHADER}"
        )

        set(SHADER_OUTPUT
            "${CMAKE_CURRENT_BINARY_DIR}/shaders/${SHADER_RELATIVE_PATH}.spv"
        )

        get_filename_component(SHADER_OUTPUT_DIR "${SHADER_OUTPUT}" DIRECTORY)

        add_custom_command(
            OUTPUT "${SHADER_OUTPUT}"
            COMMAND "${CMAKE_COMMAND}" -E make_directory "${SHADER_OUTPUT_DIR}"
            COMMAND "${VULKAN_GLSLC}"
                    --target-env=vulkan1.2
                    "${SHADER}"
                    -o "${SHADER_OUTPUT}"
            DEPENDS "${SHADER}"
            COMMENT "Compiling compute shader: ${SHADER_RELATIVE_PATH}"
            VERBATIM
        )

        list(APPEND COMPILED_SHADER_OUTPUTS "${SHADER_OUTPUT}")
    endforeach()

    if(COMPILED_SHADER_OUTPUTS)
        add_custom_target(compile_shaders ALL
            DEPENDS ${COMPILED_SHADER_OUTPUTS}
        )
    else()
        add_custom_target(compile_shaders
            COMMAND "${CMAKE_COMMAND}" -E echo "No .comp shaders found in shaders/"
        )
    endif()
else()
    message(WARNING
        "glslc was not found. C++/Vulkan code can still build, but compute "
        "shaders will not be compiled. Install the LunarG Vulkan SDK or add "
        "the directory containing glslc to PATH."
    )

    add_custom_target(compile_shaders
        COMMAND "${CMAKE_COMMAND}" -E echo "glslc unavailable; shader compilation skipped."
    )
endif()

option(LINALG_BUILD_EXAMPLE "Build the example application" OFF)

if(LINALG_BUILD_EXAMPLE)
    if(NOT EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/examples/main.cpp")
        message(FATAL_ERROR
            "LINALG_BUILD_EXAMPLE is ON, but examples/main.cpp does not exist."
        )
    endif()

    add_executable(linear_algebra_example
        examples/main.cpp
    )

    target_link_libraries(linear_algebra_example
        PRIVATE
            linear_algebra
    )

    add_dependencies(linear_algebra_example compile_shaders)
endif()
