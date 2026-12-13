set(DEAR_IMGUI_PREFIX "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGui" CACHE STRING "Path to Dear ImGui")

if (NOT IS_DIRECTORY "${DEAR_IMGUI_PREFIX}/backends")
    message(FATAL_ERROR "Building the MaterialX graph editor requires the ImGui submodule "
        "to be present. Update your repository by calling the following:\n"
        "git submodule update --init --recursive")
endif()

if(MSVC)
    add_compile_options(-wd4100 -wd4152 -wd4201 -wd4244 -wd4456)
elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    add_compile_options(-Wno-unused -Wno-deprecated -Wno-comment -Wno-unused-variable -Wno-unused-parameter -Wno-shadow)
elseif(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    add_compile_options(-Wno-format-truncation -Wno-use-after-free -Wno-comment -Wno-unused-but-set-variable -Wno-unused-parameter -Wno-shadow)
endif()

set(materialx_source
    "${CMAKE_CURRENT_SOURCE_DIR}/FileDialog.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/Graph.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/Layout.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/Main.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/RenderView.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/UiNode.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/GlslRenderPipeline.cpp")

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER)
    list(APPEND materialx_source
        "${CMAKE_CURRENT_SOURCE_DIR}/GraphEditorOslGenerator.cpp")
endif()

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER)
    list(APPEND materialx_source
        "${CMAKE_CURRENT_SOURCE_DIR}/OslTestRenderPipeline.cpp")
endif()

if (APPLE)
    list(APPEND materialx_source ${CMAKE_CURRENT_SOURCE_DIR}/FileDialog_Darwin.mm)
endif ()

set(materialx_headers
    "${CMAKE_CURRENT_SOURCE_DIR}/FileDialog.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/Graph.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/GlslRenderPipeline.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/Layout.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/RenderPipeline.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/RenderTypes.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/RenderView.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/UiNode.h")

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER)
    list(APPEND materialx_headers
        "${CMAKE_CURRENT_SOURCE_DIR}/GraphEditorOslGenerator.h")
endif()

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER)
    list(APPEND materialx_headers
        "${CMAKE_CURRENT_SOURCE_DIR}/OslTestRenderPipeline.h")
endif()

file(GLOB imgui_source "${DEAR_IMGUI_PREFIX}/*.cpp")
file(GLOB imgui_headers "${DEAR_IMGUI_PREFIX}/*.h*")

set(imgui_source ${imgui_source}
    "${DEAR_IMGUI_PREFIX}/backends/imgui_impl_glfw.cpp"
    "${DEAR_IMGUI_PREFIX}/backends/imgui_impl_opengl3.cpp"
    "${DEAR_IMGUI_PREFIX}/misc/cpp/imgui_stdlib.cpp")
set(imgui_headers ${imgui_headers}
    "${DEAR_IMGUI_PREFIX}/backends/imgui_impl_glfw.h"
    "${DEAR_IMGUI_PREFIX}/backends/imgui_impl_opengl3.h"
    "${DEAR_IMGUI_PREFIX}/misc/cpp/imgui_stdlib.h")

file(GLOB imguinode_source "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/*.cpp")
file(GLOB imguinode_headers "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/*.h*")

set(imguinode_source ${imguinode_source}
    "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/examples/blueprints-example/utilities/drawing.cpp"
    "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/examples/blueprints-example/utilities/widgets.cpp")
set(imguinode_headers ${imguinode_headers}
    "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/examples/blueprints-example/utilities/drawing.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/examples/blueprints-example/utilities/widgets.h")

assign_source_group("Source Files" ${materialx_source} ${imgui_source} ${imguinode_source})
assign_source_group("Header Files" ${materialx_headers} ${imgui_headers} ${imguinode_headers})

include_directories("${DEAR_IMGUI_PREFIX}")
include_directories("${DEAR_IMGUI_PREFIX}/backends")
include_directories("${DEAR_IMGUI_PREFIX}/misc/cpp")
include_directories("${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor")
include_directories("${CMAKE_CURRENT_SOURCE_DIR}/External/ImGuiNodeEditor/examples/blueprints-example/utilities")

set(GLFW_BUILD_EXAMPLES OFF)
set(GLFW_BUILD_TESTS OFF)
set(GLFW_BUILD_DOCS OFF)
set(GLFW_INSTALL OFF)

# Explicitly build GLFW with static libraries, independent of the broader build settings.
set(BUILD_SHARED_LIBS OFF)

add_subdirectory(External/Glfw)
set_property(TARGET glfw_minimal PROPERTY FOLDER "External")

if(MSVC)
    SET(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} /ENTRY:mainCRTStartup")
endif()

add_executable(MaterialXGraphEditor
    ${materialx_source}
    ${materialx_headers}
    ${imgui_source}
    ${imgui_headers}
    ${imguinode_source}
    ${imguinode_headers})

set(MATERIALX_LIBRARIES
    MaterialXFormat
    MaterialXGenGlsl
    MaterialXRenderGlsl)

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER)
    list(APPEND MATERIALX_LIBRARIES MaterialXGenOsl OSL::libtestrender pugixml::pugixml)

    get_filename_component(_materialx_osl_prefix "${OSL_INCLUDE_DIR}/.." ABSOLUTE)
    set(_materialx_osl_stdosl "${_materialx_osl_prefix}/share/OSL/shaders/stdosl.h")
    target_compile_definitions(MaterialXGraphEditor PRIVATE
        MATERIALX_BUILD_RENDER_OSL_TESTRENDER
        MATERIALX_OSL_STDOSL_PATH="${_materialx_osl_stdosl}")

    # The installed executable still needs OSL and its configured dependencies.
    # Record their locations so the install tree can run without an explicit
    # LD_LIBRARY_PATH.  (A package script can copy these next to the binary.)
    get_filename_component(_materialx_osl_rpath "${OSL_LIB_DIR}" ABSOLUTE)
    get_filename_component(_materialx_oiio_rpath "${OpenImageIO_DIR}/../.." ABSOLUTE)
    get_filename_component(_materialx_pugi_rpath "${pugixml_DIR}/../.." ABSOLUTE)
    set_property(TARGET MaterialXGraphEditor APPEND PROPERTY INSTALL_RPATH
        "${_materialx_osl_rpath};${_materialx_oiio_rpath};${_materialx_pugi_rpath}")
endif()

if(APPLE)
    find_library(CORE_FOUNDATION Foundation REQUIRED)
    list(APPEND MATERIALX_LIBRARIES ${CORE_FOUNDATION})
endif()

target_link_libraries(
    MaterialXGraphEditor
    PRIVATE
    ${MATERIALX_LIBRARIES}
 	glfw_minimal)

install(TARGETS MaterialXGraphEditor
    EXPORT MaterialX
    RUNTIME DESTINATION ${MATERIALX_INSTALL_BIN_PATH})

if(MATERIALX_BUILD_RENDER_OSL_TESTRENDER AND MATERIALX_OSL_BUNDLE_RUNTIME)
    # Install the OSL runtime closure that was copied beside the build-tree
    # executable so the install tree is relocatable as well.
    install(CODE
        "file(GLOB _materialx_osl_runtime_libs
            \"$<TARGET_FILE_DIR:MaterialXGraphEditor>/*.so*\"
            \"$<TARGET_FILE_DIR:MaterialXGraphEditor>/*.dylib*\"
            \"$<TARGET_FILE_DIR:MaterialXGraphEditor>/*.dll\")
         if(_materialx_osl_runtime_libs)
            file(INSTALL \${_materialx_osl_runtime_libs}
                DESTINATION \"\${CMAKE_INSTALL_PREFIX}/${MATERIALX_INSTALL_BIN_PATH}\")
         endif()")
endif()

if(MSVC)
    install(FILES $<TARGET_PDB_FILE:MaterialXGraphEditor>
            DESTINATION ${MATERIALX_INSTALL_BIN_PATH} OPTIONAL)
endif()
