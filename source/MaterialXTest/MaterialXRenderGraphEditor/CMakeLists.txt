set(source "${CMAKE_CURRENT_SOURCE_DIR}/RenderGraphEditor.cpp")

target_sources(MaterialXTest PUBLIC
    ${source}
    ${CMAKE_SOURCE_DIR}/source/MaterialXGraphEditor/GraphEditorOslGenerator.cpp)

add_tests("${source}")

assign_source_group("Source Files" ${source})

# Locate stdosl.h using the same fallbacks as the graph editor target.
if(MATERIALX_OSL_INCLUDE_PATH)
    set(_materialx_grapheditor_stdosl "${MATERIALX_OSL_INCLUDE_PATH}/stdosl.h")
elseif(MATERIALX_OSL_EMBEDDED AND MATERIALX_OSL_SOURCE_ROOT AND
       EXISTS "${MATERIALX_OSL_SOURCE_ROOT}/src/shaders/stdosl.h")
    set(_materialx_grapheditor_stdosl
        "${MATERIALX_OSL_SOURCE_ROOT}/src/shaders/stdosl.h")
elseif(MATERIALX_OSL_EMBEDDED)
    set(_materialx_grapheditor_stdosl
        "${CMAKE_INSTALL_PREFIX}/share/OSL/shaders/stdosl.h")
else()
    set(_materialx_grapheditor_stdosl "")
endif()

target_compile_definitions(MaterialXTest PRIVATE
    MATERIALX_GRAPHEDITOR_STDOSL_PATH="${_materialx_grapheditor_stdosl}")

if(NOT TARGET OpenImageIO::OpenImageIO)
    find_package(OpenImageIO CONFIG REQUIRED)
endif()
target_link_libraries(MaterialXTest OSL::libtestrender OpenImageIO::OpenImageIO)
if(TARGET pugixml::pugixml)
    target_link_libraries(MaterialXTest pugixml::pugixml)
endif()
