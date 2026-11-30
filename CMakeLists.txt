# template_grid: Beam grids on a massing: bays, facades, storeys and slabs, a template of wood (https://github.com/petrasvestartas/wood).
#
# Built two ways:
#   - inside wood, as the submodule wood/templates/grid: wood is configured already and builds this
#     template's examples and tests with its own (WOOD_TEMPLATE_TARGETS);
#   - on its own, `cmake -S . -B build`: wood from WOOD_LOCAL, else ../wood beside this repository, else a
#     clone of wood main (without its template submodules); only wood_core is built from it.
cmake_minimum_required(VERSION 3.27)
project(template_grid CXX)

# ═══════════════════════════════════════════════════════════════════════════
# wood
# ═══════════════════════════════════════════════════════════════════════════
if(NOT TARGET wood_core)
    set(CMAKE_CXX_STANDARD 23)
    set(CMAKE_CXX_STANDARD_REQUIRED True)
    set(CMAKE_BUILD_TYPE Release)
    set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
    if(MSVC)
        add_compile_options(/utf-8)
    endif()
    set(WOOD_LOCAL "$ENV{WOOD_LOCAL}" CACHE PATH "Local wood checkout; ../wood beside this repository, or a clone of wood main when empty")
    if(NOT WOOD_LOCAL AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/../wood/CMakeLists.txt")
        set(WOOD_LOCAL "${CMAKE_CURRENT_SOURCE_DIR}/../wood")
    endif()
    include(FetchContent)
    if(WOOD_LOCAL)
        message(STATUS "template_grid: using local wood at ${WOOD_LOCAL}")
        add_subdirectory(${WOOD_LOCAL} ${CMAKE_BINARY_DIR}/wood)
    else()
        FetchContent_Declare(wood
            GIT_REPOSITORY https://github.com/petrasvestartas/wood.git
            GIT_TAG        main
            GIT_SHALLOW    TRUE
            GIT_SUBMODULES ""
        )
        FetchContent_MakeAvailable(wood)
    endif()
    set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR})
endif()

# ═══════════════════════════════════════════════════════════════════════════
# The template
# ═══════════════════════════════════════════════════════════════════════════
# Headers are included from this repository's root, as `src/templates/grid/...`, the same path as inside wood.
add_library(template_grid STATIC
    src/templates/grid/grid.cpp
    src/templates/grid/grid_designs.cpp
    src/templates/grid/grid_guide.cpp
)
target_include_directories(template_grid PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
target_link_libraries(template_grid PUBLIC $<COMPILE_ONLY:wood_core>)
if(NOT MSVC)
    target_compile_options(template_grid PRIVATE -Wall -Wextra -Wpedantic)
endif()
target_precompile_headers(template_grid REUSE_FROM wood_core)

# examples, tests and tools: when this repository is the project, or wood builds its templates' targets
if(NOT PROJECT_IS_TOP_LEVEL AND NOT WOOD_TEMPLATE_TARGETS)
    return()
endif()
if(PROJECT_IS_TOP_LEVEL)
    enable_testing()
endif()

# ═══════════════════════════════════════════════════════════════════════════
# Examples
# ═══════════════════════════════════════════════════════════════════════════
set(TEMPLATE_GRID_EXAMPLES
    templates_grid_1_bay_framing
    templates_grid_2_footprints
    templates_grid_3_facades
    templates_grid_4_developed_facade
    templates_grid_5_multistorey
    templates_grid_6_beam_grids
    templates_grid_7_slabs
)
foreach(example IN LISTS TEMPLATE_GRID_EXAMPLES)
    ADD_EXE(${example} examples/${example}.cpp)
    target_link_libraries(${example} PRIVATE template_grid)
endforeach()

# ═══════════════════════════════════════════════════════════════════════════
# Tests
# ═══════════════════════════════════════════════════════════════════════════
# Each throws with what it measured when a check fails; ctest runs them, from this repository's root.
foreach(test IN ITEMS grid_massing grid_assembly)
    ADD_EXE(${test} tests/${test}.cpp)
    target_link_libraries(${test} PRIVATE template_grid)
    add_test(NAME ${test} COMMAND $<TARGET_FILE:${test}> WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR})
    set_tests_properties(${test} PROPERTIES LABELS template)
endforeach()
