cmake_minimum_required(VERSION 3.31)
project(iiDecision VERSION 0.0.5 LANGUAGES CXX)
set(iiDecision_SPDX_LICENSE "Apache-2.0")
include(./cmake/ModuleImports.cmake)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)
include(CTest)
if(PROJECT_IS_TOP_LEVEL AND UNIX AND CMAKE_CURRENT_BINARY_DIR STREQUAL "${CMAKE_CURRENT_SOURCE_DIR}/build")
    include(cmake/ResourceLinks.cmake)
    decision_compat_links("${CMAKE_CURRENT_SOURCE_DIR}/resources" "${CMAKE_CURRENT_BINARY_DIR}")
endif()
option(BUILD_SHARED_LIBS "Build iiDecision as a shared library" ON)
if(EMSCRIPTEN AND BUILD_SHARED_LIBS)
    set_property(GLOBAL PROPERTY TARGET_SUPPORTS_SHARED_LIBS TRUE)
endif()
option(IIDECISION_BUILD_EXAMPLES "Build the first-candidate example" OFF)
list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
foreach(_backend MLX OPENCL)
    set(IIDECISION_HAS_${_backend} FALSE)
    set(IIDECISION_${_backend} "AUTO" CACHE STRING "${_backend} backend: AUTO, ON or OFF")
    set_property(CACHE IIDECISION_${_backend} PROPERTY STRINGS AUTO ON OFF)
    if(NOT IIDECISION_${_backend} MATCHES "^(AUTO|ON|OFF)$")
        message(FATAL_ERROR "IIDECISION_${_backend} must be AUTO, ON or OFF")
    endif()
endforeach()
find_package(Threads REQUIRED)

if(PROJECT_IS_TOP_LEVEL AND CMAKE_INSTALL_PREFIX_INITIALIZED_TO_DEFAULT)
    if(DEFINED ENV{HOME} AND NOT "$ENV{HOME}" STREQUAL "")
        set(CMAKE_INSTALL_PREFIX "$ENV{HOME}/.local/SDK/iiDecision" CACHE PATH "Install prefix" FORCE)
    elseif(DEFINED ENV{USERPROFILE} AND NOT "$ENV{USERPROFILE}" STREQUAL "")
        set(CMAKE_INSTALL_PREFIX "$ENV{USERPROFILE}/.local/SDK/iiDecision" CACHE PATH "Install prefix" FORCE)
    endif()
endif()

set(_decision_public_headers
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Decision/IDecisionMaker.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Decision/FirstCandidateDecisionMaker.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Decision/ExactDecisionMaker.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Evaluation/Evaluation.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/RAG/RagDecisionGate.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Laya/LayaEvidenceScorer.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Laya/LayaDecisionMaker.h"
    "${CMAKE_CURRENT_SOURCE_DIR}/src/Acceleration/Acceleration.h")
foreach(_header IN LISTS _decision_public_headers)
    get_filename_component(_name "${_header}" NAME)
    file(GENERATE OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/include/iiDecision/${_name}"
        CONTENT "#pragma once\n#include \"${_header}\"\n")
endforeach()

add_library(iiDecision
    src/Decision/FirstCandidateDecisionMaker.cpp
    src/Decision/ExactDecisionMaker.cpp
    src/Evaluation/Evaluation.cpp
    src/RAG/RagDecisionGate.cpp
    src/Laya/LayaEvidenceScorer.cpp
    src/Laya/LayaDecisionMaker.cpp
    src/Acceleration/Acceleration.cpp
    src/backends/Mlx.cpp
    src/backends/Metal.cpp
    src/backends/OpenCl.cpp
    src/backends/Vulkan.cpp)
add_library(iiDecision::iiDecision ALIAS iiDecision)
target_compile_features(iiDecision PUBLIC cxx_std_23)
target_link_libraries(iiDecision PRIVATE Threads::Threads)
if(NOT IIDECISION_MLX STREQUAL "OFF")
    find_package(MLX 0.32 CONFIG QUIET)
    if(MLX_FOUND)
        set(IIDECISION_HAS_MLX TRUE)
        target_compile_definitions(iiDecision PRIVATE IIDECISION_HAS_MLX)
        target_link_libraries(iiDecision PRIVATE mlx)
    elseif(IIDECISION_MLX STREQUAL "ON")
        message(FATAL_ERROR "MLX 0.32+ C++ SDK is required; set MLX_DIR")
    endif()
endif()
if(NOT IIDECISION_OPENCL STREQUAL "OFF")
    find_package(OpenCL QUIET)
    if(OpenCL_FOUND)
        set(IIDECISION_HAS_OPENCL TRUE)
        target_compile_definitions(iiDecision PRIVATE IIDECISION_HAS_OPENCL)
        target_link_libraries(iiDecision PRIVATE OpenCL::OpenCL)
    elseif(IIDECISION_OPENCL STREQUAL "ON")
        message(FATAL_ERROR "OpenCL SDK is required")
    endif()
endif()
foreach(_api METAL VULKAN)
    if(DEFINED IIDECISION_${_api} AND NOT IIDECISION_${_api} STREQUAL "OFF")
        message(WARNING "IIDECISION_${_api} no longer enables a built-in backend; supply the separately built application GPU adapter")
    endif()
endforeach()
if(BUILD_SHARED_LIBS)
    # Preserve dependency loader paths for installed consumers without exposing
    # vendor headers or compiler flags through the public C++ contract.
    if(IIDECISION_HAS_MLX)
        target_link_libraries(iiDecision INTERFACE "$<LINK_ONLY:mlx>")
    endif()
endif()
target_include_directories(iiDecision PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/src>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>)
target_include_directories(iiDecision PRIVATE "${CMAKE_CURRENT_SOURCE_DIR}/src/Core")
set_target_properties(iiDecision PROPERTIES
    CXX_EXTENSIONS OFF
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    WINDOWS_EXPORT_ALL_SYMBOLS ON)
if(BUILD_SHARED_LIBS)
    if(CMAKE_SYSTEM_NAME STREQUAL "iOS")
        set_target_properties(iiDecision PROPERTIES FRAMEWORK TRUE FRAMEWORK_VERSION A
            MACOSX_FRAMEWORK_IDENTIFIER "com.iisacc.iiDecision")
    elseif(EMSCRIPTEN)
        target_compile_options(iiDecision PRIVATE -fPIC -sSIDE_MODULE=1)
        target_link_options(iiDecision PRIVATE -sSIDE_MODULE=1)
    elseif(APPLE)
        set_property(TARGET iiDecision APPEND PROPERTY INSTALL_RPATH "@loader_path")
    elseif(UNIX)
        set_property(TARGET iiDecision APPEND PROPERTY INSTALL_RPATH "$ORIGIN")
    endif()
    if(BUILD_TESTING AND NOT CMAKE_CROSSCOMPILING)
        add_test(NAME iiDecision.shared_type COMMAND ${CMAKE_COMMAND}
            "-DTARGET_TYPE=$<TARGET_PROPERTY:iiDecision,TYPE>" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/shared_target_type.cmake")
    endif()
endif()
if(MSVC)
    target_compile_options(iiDecision PRIVATE /W4 /fp:strict)
    target_compile_definitions(iiDecision PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN)
else()
    target_compile_options(iiDecision PRIVATE -Wall -Wextra -Wpedantic -fno-fast-math -ffp-contract=off)
endif()

install(TARGETS iiDecision EXPORT iiDecisionTargets
    ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
    RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR} FRAMEWORK DESTINATION ${CMAKE_INSTALL_LIBDIR})
install(FILES ${_decision_public_headers} DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/iiDecision)
set(_package_dir "${CMAKE_INSTALL_LIBDIR}/cmake/iiDecision")
configure_package_config_file(cmake/iiDecisionConfig.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/iiDecisionConfig.cmake"
    INSTALL_DESTINATION "${_package_dir}")
write_basic_package_version_file("${CMAKE_CURRENT_BINARY_DIR}/iiDecisionConfigVersion.cmake"
    VERSION ${PROJECT_VERSION} COMPATIBILITY SameMajorVersion)
install(EXPORT iiDecisionTargets NAMESPACE iiDecision:: DESTINATION "${_package_dir}")
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/iiDecisionConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/iiDecisionConfigVersion.cmake" DESTINATION "${_package_dir}")
install(FILES README.md DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision")
install(FILES LICENSE NOTICE DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision")
install(DIRECTORY docs/ DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision/docs")
install(DIRECTORY examples/gpu-adapter DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision/examples"
    PATTERN "*.iisacc.json" EXCLUDE PATTERN ".*.iisacc-preview" EXCLUDE PATTERN ".iisacc-temporary.lock" EXCLUDE)
install(FILES tests/acceleration.cpp tests/consumer/gpu.cpp
    DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision/examples/gpu-adapter/tests")
install(DIRECTORY third_party/ DESTINATION "${CMAKE_INSTALL_DATADIR}/iiDecision/third_party")

if(BUILD_TESTING)
    find_package(Python3 REQUIRED COMPONENTS Interpreter)
    set(_decision_user_home "$ENV{HOME}")
    if(_decision_user_home STREQUAL "")
        set(_decision_user_home "$ENV{USERPROFILE}")
    endif()
    set(IIDECISION_TEST_PROVIDER_PYTHON_DIR
        "${_decision_user_home}/.local/SDK/iiFileProvider/share/iiFileProvider/python"
        CACHE PATH "iiFileProvider Python adapter used by the resource test runner")
    unset(_decision_user_home)
    function(decision_resource_test name)
        add_test(NAME "${name}" COMMAND "${Python3_EXECUTABLE}" -B
            "${CMAKE_CURRENT_SOURCE_DIR}/tests/resource_runner.py"
            "${IIDECISION_TEST_PROVIDER_PYTHON_DIR}"
            "${CMAKE_CURRENT_SOURCE_DIR}/resources" ${ARGN})
    endfunction()
    add_test(NAME iiDecision.resource_runner COMMAND "${CMAKE_COMMAND}" -E env
        "PYTHONPATH=${IIDECISION_TEST_PROVIDER_PYTHON_DIR}" "${Python3_EXECUTABLE}" -B
        "${CMAKE_CURRENT_SOURCE_DIR}/tests/test_resource_runner.py")
    if(UNIX)
        decision_resource_test(iiDecision.resource_links "${Python3_EXECUTABLE}" -B
            "${CMAKE_CURRENT_SOURCE_DIR}/tests/test_resource_links.py" "${CMAKE_COMMAND}"
            "${IIDECISION_TEST_PROVIDER_PYTHON_DIR}" "@WORK@")
        decision_resource_test(iiDecision.install_policy "${Python3_EXECUTABLE}" -B
            "${CMAKE_CURRENT_SOURCE_DIR}/tests/test_install_policy.py" "@WORK@")
    endif()
    add_test(NAME iiDecision.production_defaults COMMAND "${CMAKE_COMMAND}"
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" "-DBINARY_ROOT=${CMAKE_CURRENT_BINARY_DIR}"
        -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/production_defaults.cmake")
    add_test(NAME iiDecision.source_layout COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/source_layout.cmake")
    add_test(NAME iiDecision.sdk_boundary COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/sdk_boundary.cmake")
    add_test(NAME iiDecision.license COMMAND ${CMAKE_COMMAND}
        "-DSOURCE_ROOT=${CMAKE_CURRENT_SOURCE_DIR}" "-DBINARY_ROOT=${CMAKE_CURRENT_BINARY_DIR}"
        -P "${CMAKE_CURRENT_SOURCE_DIR}/tests/license.cmake")
    add_executable(iiDecisionRagTests tests/rag.cpp)
    target_link_libraries(iiDecisionRagTests PRIVATE iiDecision::iiDecision)
    foreach(_case Answerability Multimodal Ranking Boundaries Workflow Validation Ownership)
        add_test(NAME "iiDecision.Rag.${_case}" COMMAND iiDecisionRagTests "${_case}")
        set_tests_properties("iiDecision.Rag.${_case}" PROPERTIES TIMEOUT 30)
    endforeach()
    add_executable(iiDecisionLayaTests tests/laya.cpp)
    target_link_libraries(iiDecisionLayaTests PRIVATE iiDecision::iiDecision)
    add_test(NAME iiDecision.Laya.Retired COMMAND iiDecisionLayaTests)
    add_executable(iiDecisionAccelerationTests tests/acceleration.cpp)
    target_link_libraries(iiDecisionAccelerationTests PRIVATE iiDecision::iiDecision)
    foreach(_case Scalar Scheduling Integration)
        add_test(NAME "iiDecision.Acceleration.${_case}" COMMAND iiDecisionAccelerationTests "${_case}")
        set_tests_properties("iiDecision.Acceleration.${_case}" PROPERTIES TIMEOUT 60)
    endforeach()
    foreach(_backend mlx opencl)
        add_test(NAME "iiDecision.Acceleration.${_backend}" COMMAND iiDecisionAccelerationTests Devices "${_backend}/")
        set_tests_properties("iiDecision.Acceleration.${_backend}" PROPERTIES TIMEOUT 120 SKIP_RETURN_CODE 77)
    endforeach()
    add_executable(iiDecisionTests tests/decision.cpp)
    target_link_libraries(iiDecisionTests PRIVATE iiDecision::iiDecision)
    foreach(_case SelectsFirstCandidate RejectsEmptyCandidates)
        add_test(NAME "FirstCandidateDecisionMaker.${_case}" COMMAND iiDecisionTests "${_case}")
        set_tests_properties("FirstCandidateDecisionMaker.${_case}" PROPERTIES TIMEOUT 20)
    endforeach()
    add_executable(iiDecisionProbabilityTests tests/probability.cpp)
    target_link_libraries(iiDecisionProbabilityTests PRIVATE iiDecision::iiDecision)
    foreach(_case Prior Conditioning Correlation RareEvidence LogRange Permutation Validation ZeroMass Tie Evaluation EvaluationValidation)
        add_test(NAME "iiDecision.${_case}" COMMAND iiDecisionProbabilityTests "${_case}")
        set_tests_properties("iiDecision.${_case}" PROPERTIES TIMEOUT 20)
    endforeach()
    add_executable(iiDecisionOracleDriver tests/oracle_driver.cpp)
    target_link_libraries(iiDecisionOracleDriver PRIVATE iiDecision::iiDecision)
    decision_resource_test(iiDecision.DecimalOracle "${Python3_EXECUTABLE}" -B
        "${CMAKE_CURRENT_SOURCE_DIR}/tests/decimal_oracle.py"
        "$<TARGET_FILE:iiDecisionOracleDriver>" "@WORK@/decimal-oracle.json")
    set_tests_properties(iiDecision.DecimalOracle PROPERTIES TIMEOUT 120)
endif()
if(IIDECISION_BUILD_EXAMPLES)
    add_executable(iiDecisionRagExample examples/rag.cpp)
    target_link_libraries(iiDecisionRagExample PRIVATE iiDecision::iiDecision)
    add_executable(iiDecisionLayaExample examples/laya.cpp)
    target_link_libraries(iiDecisionLayaExample PRIVATE iiDecision::iiDecision)
    add_executable(iiDecisionExample examples/first_candidate.cpp)
    target_link_libraries(iiDecisionExample PRIVATE iiDecision::iiDecision)
    add_executable(iiDecisionProbabilityExample examples/probability.cpp)
    target_link_libraries(iiDecisionProbabilityExample PRIVATE iiDecision::iiDecision)
    add_executable(iiDecisionAccelerationExample examples/acceleration.cpp)
    target_link_libraries(iiDecisionAccelerationExample PRIVATE iiDecision::iiDecision)
    if(BUILD_TESTING)
        add_test(NAME iiDecision.RagExample COMMAND iiDecisionRagExample)
        set_tests_properties(iiDecision.RagExample PROPERTIES
            TIMEOUT 30 PASS_REGULAR_EXPRESSION "citation=guide:17")
        add_test(NAME iiDecision.Example COMMAND iiDecisionExample)
        set_tests_properties(iiDecision.Example PROPERTIES
            TIMEOUT 20 PASS_REGULAR_EXPRESSION "^A")
        add_test(NAME iiDecision.ProbabilityExample COMMAND iiDecisionProbabilityExample)
        set_tests_properties(iiDecision.ProbabilityExample PROPERTIES
            TIMEOUT 20 PASS_REGULAR_EXPRESSION "selected=A")
    endif()
endif()


configure_file(cmake/RemoveRetiredRuntimes.cmake.in
    "${CMAKE_CURRENT_BINARY_DIR}/RemoveRetiredRuntimes.cmake" @ONLY)
install(SCRIPT "${CMAKE_CURRENT_BINARY_DIR}/RemoveRetiredRuntimes.cmake")
