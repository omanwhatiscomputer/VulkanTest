cmake_minimum_required(VERSION 3.16)
project(VulkanTest CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(Vulkan REQUIRED)
find_package(glfw3 REQUIRED)
find_package(glm REQUIRED)

add_executable(VulkanTest main.cpp)

target_link_libraries(VulkanTest PRIVATE Vulkan::Vulkan glfw glm::glm)

# Recompile shaders with glslc and copy alongside the executable.
find_program(GLSLC glslc REQUIRED)

# main.cpp loads "shaders/vert.spv" and "shaders/frag.spv" relative to the
# working directory, so the compiled outputs must keep those exact names.
set(SHADER_OUTPUTS vert frag)
set(SHADER_SOURCES shader.vert shader.frag)

foreach(SHADER_SRC SHADER_OUT IN ZIP_LISTS SHADER_SOURCES SHADER_OUTPUTS)
    set(SRC ${CMAKE_SOURCE_DIR}/shaders/${SHADER_SRC})
    set(SPIRV ${CMAKE_BINARY_DIR}/shaders/${SHADER_OUT}.spv)
    add_custom_command(
        OUTPUT ${SPIRV}
        COMMAND ${CMAKE_COMMAND} -E make_directory ${CMAKE_BINARY_DIR}/shaders
        COMMAND ${GLSLC} ${SRC} -o ${SPIRV}
        DEPENDS ${SRC}
        VERBATIM
    )
    list(APPEND SPIRV_BINARIES ${SPIRV})
endforeach()

add_custom_target(Shaders DEPENDS ${SPIRV_BINARIES})
add_dependencies(VulkanTest Shaders)
