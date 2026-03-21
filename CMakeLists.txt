cmake_minimum_required(VERSION 3.20)

project(SYNLIG VERSION 1.84 LANGUAGES CXX)

# ------------------------------------------------------------
# Build configuration
# ------------------------------------------------------------

if(NOT CMAKE_BUILD_TYPE)
    set(CMAKE_BUILD_TYPE Release CACHE STRING "Build type" FORCE)
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

include(ProcessorCount)
ProcessorCount(CPU_CORES)
if(NOT CPU_CORES)
    set(CPU_CORES 4)
endif()

# ------------------------------------------------------------
# Initialize Git submodules automatically
# ------------------------------------------------------------
find_package(Git QUIET)

# if(GIT_FOUND AND EXISTS "${PROJECT_SOURCE_DIR}/.git")
#     option(GIT_SUBMODULE "Check submodules during build" ON)

#     if(GIT_SUBMODULE)
#         message(STATUS "Updating git submodules...")
#         execute_process(
#             # COMMAND ${GIT_EXECUTABLE} submodule update --init --recursive
#             WORKING_DIRECTORY ${PROJECT_SOURCE_DIR}
#             RESULT_VARIABLE GIT_SUBMOD_RESULT
#         )

#         if(NOT GIT_SUBMOD_RESULT EQUAL 0)
#             message(FATAL_ERROR
#                 "git submodule update --init --recursive failed.\n"
#                 "Please run it manually and try again."
#             )
#         endif()
#     endif()
# endif()

# ------------------------------------------------------------
# Options
# ------------------------------------------------------------

option(SYNLIG_USE_HOST_SURELOG "Use system Surelog/UHDM" OFF)
option(SYNLIG_WITH_TCMALLOC "Use tcmalloc allocator" OFF)
option(SYNLIG_BUILD_TESTS "Build tests" OFF)

set(INSTALL_DIR ${PROJECT_SOURCE_DIR}/out)

# ------------------------------------------------------------
# Version information
# ------------------------------------------------------------

# if(EXISTS "${CMAKE_SOURCE_DIR}/.git")
#     execute_process(
#         COMMAND git rev-parse HEAD
#         WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
#         OUTPUT_VARIABLE SYNLIG_VERSION_COMMIT_SHA
#         OUTPUT_STRIP_TRAILING_WHITESPACE
#     )
# else()
#     set(SYNLIG_VERSION_COMMIT_SHA "release")
# endif()

# message(STATUS
# "Building Synlig v${PROJECT_VERSION} [${SYNLIG_VERSION_COMMIT_SHA}]")

# ------------------------------------------------------------
# Yosys (vendored)
# ------------------------------------------------------------

set(YOSYS_SOURCE_DIR ${PROJECT_SOURCE_DIR}/third_party/yosys)
set(YOSYS_BINARY ${YOSYS_SOURCE_DIR}/yosys)

add_custom_command(
    OUTPUT ${YOSYS_BINARY}
    # COMMAND make config-gcc #uncomment it for the first time
    COMMAND make CONFIG=gcc -j${CPU_CORES}
    WORKING_DIRECTORY ${YOSYS_SOURCE_DIR}
)

add_custom_target(yosys_build DEPENDS ${YOSYS_BINARY})

# ------------------------------------------------------------
# UHDM / Surelog
# ------------------------------------------------------------

if(SYNLIG_USE_HOST_SURELOG)

    # find_package(Surelog REQUIRED)
    find_package(UHDM REQUIRED)

    set(UHDM_LIBRARY uhdm::uhdm)
    set(UHDM_INCLUDE_DIRS "")

else()

    set(UHDM_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(UHDM_WITH_PYTHON OFF CACHE BOOL "" FORCE)
    add_subdirectory(third_party/uhdm)

    set(UHDM_LIBRARY uhdm)
    get_target_property(UHDM_INCLUDE_DIRS uhdm INCLUDE_DIRECTORIES)

endif()

# ------------------------------------------------------------
# Optional tcmalloc
# ------------------------------------------------------------

if(SYNLIG_WITH_TCMALLOC)

    find_library(TCMALLOC_LIBRARY tcmalloc)

    if(TCMALLOC_LIBRARY)
        message(STATUS "Using tcmalloc")
        set(EXTRA_LIBS ${TCMALLOC_LIBRARY})
    endif()

endif()

# ------------------------------------------------------------
# Output directories
# ------------------------------------------------------------

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/lib)

# ------------------------------------------------------------
# Source files
# ------------------------------------------------------------

set(SYNLIG_SRC
    src/uhdm_ast_frontend.cc
    src/uhdm_ast.cc
    src/uhdm_common_frontend.cc
    src/yosys_ast/synlig_const2ast.cc
    src/yosys_ast/synlig_ilang.cc
    src/yosys_ast/synlig_edif.cc
    src/yosys_ast/synlig_simplify.cc
)

# ------------------------------------------------------------
# Synlig plugin
# ------------------------------------------------------------

add_library(synlig SHARED ${SYNLIG_SRC})

# Ensure Yosys builds before plugin
add_dependencies(synlig yosys_build)

target_include_directories(synlig PRIVATE
    ${PROJECT_SOURCE_DIR}/third_party/yosys
    ${PROJECT_SOURCE_DIR}/third_party/yosys/kernel
    ${PROJECT_SOURCE_DIR}/src/utils
    ${PROJECT_SOURCE_DIR}/src/yosys_ast

    ${UHDM_INCLUDE_DIRS}
)

target_compile_definitions(synlig PRIVATE _YOSYS_)
target_link_libraries(synlig
    PRIVATE
        ${UHDM_LIBRARY}
        ${EXTRA_LIBS}
)

# ------------------------------------------------------------
# Plugin properties
# ------------------------------------------------------------

set_target_properties(synlig PROPERTIES
    OUTPUT_NAME "systemverilog"
    PREFIX ""
    SUFFIX ".so"
    SOVERSION "${PROJECT_VERSION}"
)

if(APPLE)
    set_target_properties(synlig PROPERTIES
        LINK_FLAGS "-undefined dynamic_lookup")
endif()

# ------------------------------------------------------------
# Install
# ------------------------------------------------------------

install(TARGETS synlig
    LIBRARY DESTINATION share/yosys/plugins
)

install(
    PROGRAMS ${PROJECT_SOURCE_DIR}/third_party/yosys/yosys
    DESTINATION ${CMAKE_INSTALL_PREFIX}/bin
)

# Install yosys-abc binary
install(
    FILES ${PROJECT_SOURCE_DIR}/third_party/yosys/yosys-abc
    DESTINATION ${CMAKE_INSTALL_PREFIX}/bin
)

# Install techmap.v
install(
    FILES ${PROJECT_SOURCE_DIR}/third_party/yosys/share/techmap.v
    DESTINATION ${CMAKE_INSTALL_PREFIX}/share/yosys
)
