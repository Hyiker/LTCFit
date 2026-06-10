cmake_minimum_required(VERSION 3.21)

if(POLICY CMP0091)
    cmake_policy(SET CMP0091 NEW)
endif()

project(LTCFit LANGUAGES CXX)

set(LTCFIT_CPM_FILE "${PROJECT_SOURCE_DIR}/cmake/CPM.cmake")
if(NOT EXISTS "${LTCFIT_CPM_FILE}")
    message(FATAL_ERROR
        "CPM.cmake not found. Please download it to: ${LTCFIT_CPM_FILE}"
    )
endif()
include("${LTCFIT_CPM_FILE}")

CPMAddPackage(
    NAME glm
    GITHUB_REPOSITORY g-truc/glm
    GIT_TAG 1.0.1
    OPTIONS
        "GLM_BUILD_TESTS OFF"
)

if(NOT TARGET glm::glm AND TARGET glm)
    add_library(glm::glm ALIAS glm)
endif()

add_executable(fitLTC)

target_sources(fitLTC
    PRIVATE
        fitLTC.cpp
        dds.cpp
        LTC.h
        brdf.h
        brdf_beckmann.h
        brdf_disneyDiffuse.h
        brdf_frostbiteDiffuse.h
        brdf_ggx.h
        CImg.h
        dds.h
        export.h
        nelder_mead.h
        plot.h
)

target_compile_features(fitLTC PRIVATE cxx_std_11)

target_include_directories(fitLTC
    PRIVATE
        "${PROJECT_SOURCE_DIR}"
)

target_compile_definitions(fitLTC
    PRIVATE
        cimg_display=0
)

target_link_libraries(fitLTC PRIVATE glm::glm)

if(WIN32)
    target_compile_definitions(fitLTC
        PRIVATE
            _CRT_SECURE_NO_WARNINGS
            NOMINMAX
            WIN32_LEAN_AND_MEAN
    )
endif()

if(MSVC)
    target_compile_options(fitLTC PRIVATE /W3 /EHsc)
    set_property(TARGET fitLTC PROPERTY
        MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>DLL"
    )
else()
    target_compile_options(fitLTC PRIVATE -Wall -Wextra -Wpedantic)
endif()

set_target_properties(fitLTC PROPERTIES
    RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
    VS_DEBUGGER_WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
)

file(MAKE_DIRECTORY "${PROJECT_SOURCE_DIR}/results")

add_custom_target(run-fitLTC
    COMMAND $<TARGET_FILE:fitLTC>
    DEPENDS fitLTC
    WORKING_DIRECTORY "${PROJECT_SOURCE_DIR}"
    USES_TERMINAL
)
