cmake_minimum_required(VERSION 3.20)
project(chronos_deps VERSION 1.0.0 LANGUAGES CXX
        DESCRIPTION "Third-party dependency aggregation for Chronos HFT platform")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ── Dependency cache ──────────────────────────────────────────────
set(FETCHCONTENT_BASE_DIR "${CMAKE_SOURCE_DIR}/_deps_cache"
    CACHE PATH "FetchContent base directory")
set(FETCHCONTENT_QUIET OFF CACHE BOOL "Show download progress" FORCE)

include(FetchContent)

# ── fpm: Fixed Point Math (header-only) ───────────────────────────
FetchContent_Declare(
    fpm
    GIT_REPOSITORY https://github.com/MikeLankamp/fpm.git
    GIT_TAG v1.1.0
    GIT_SHALLOW TRUE
)
FetchContent_GetProperties(fpm)
if(NOT fpm_POPULATED)
    FetchContent_Populate(fpm)
endif()
add_library(fpm INTERFACE)
target_include_directories(fpm INTERFACE ${fpm_SOURCE_DIR}/include)
message(STATUS "✓ fpm v1.1.0")

# ── yaml-cpp: YAML config parsing ─────────────────────────────────
FetchContent_Declare(
    yaml-cpp
    GIT_REPOSITORY https://github.com/jbeder/yaml-cpp.git
    GIT_TAG yaml-cpp-0.8.0
    GIT_SHALLOW TRUE
)
set(YAML_CPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(YAML_CPP_BUILD_TOOLS OFF CACHE BOOL "" FORCE)
set(YAML_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(yaml-cpp)
message(STATUS "✓ yaml-cpp 0.8.0")

# ── gflags: CLI flag parsing ──────────────────────────────────────
FetchContent_Declare(
    gflags
    GIT_REPOSITORY https://github.com/gflags/gflags.git
    GIT_TAG v2.2.2
    GIT_SHALLOW TRUE
)
set(GFLAGS_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
set(GFLAGS_BUILD_STATIC_LIBS ON CACHE BOOL "" FORCE)
set(GFLAGS_BUILD_TESTING OFF CACHE BOOL "" FORCE)
set(GFLAGS_INSTALL OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(gflags)
message(STATUS "✓ gflags v2.2.2")

# ── spdlog: structured logging (header-only mode) ─────────────────
FetchContent_Declare(
    spdlog
    GIT_REPOSITORY https://github.com/gabime/spdlog.git
    GIT_TAG v1.13.0
    GIT_SHALLOW TRUE
)
set(SPDLOG_BUILD_SHARED OFF CACHE BOOL "" FORCE)
set(SPDLOG_BUILD_EXAMPLE OFF CACHE BOOL "" FORCE)
set(SPDLOG_BUILD_TESTS OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(spdlog)
message(STATUS "✓ spdlog v1.13.0")

# ── nlohmann_json: JSON for API responses ─────────────────────────
FetchContent_Declare(
    nlohmann_json
    GIT_REPOSITORY https://github.com/nlohmann/json.git
    GIT_TAG v3.11.3
    GIT_SHALLOW TRUE
)
FetchContent_MakeAvailable(nlohmann_json)
message(STATUS "✓ nlohmann_json v3.11.3")

# ── simdjson: SIMD-accelerated JSON parsing ───────────────────────
FetchContent_Declare(
    simdjson
    GIT_REPOSITORY https://github.com/simdjson/simdjson.git
    GIT_TAG v3.10.1
    GIT_SHALLOW TRUE
)
set(SIMDJSON_DEVELOPER_MODE OFF CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(simdjson)
message(STATUS "✓ simdjson v3.10.1")

# ── Aggregate INTERFACE target ────────────────────────────────────
add_library(chronos_deps INTERFACE)
target_link_libraries(chronos_deps INTERFACE
    fpm
    yaml-cpp
    gflags
    spdlog::spdlog
    nlohmann_json::nlohmann_json
    simdjson::simdjson
)

# ── Convenience: system deps that consumers may also need ─────────
find_package(Threads REQUIRED)
target_link_libraries(chronos_deps INTERFACE Threads::Threads)

# ── Optional: Google Test (consumers enable via BUILD_TESTS) ──────
option(BUILD_TESTS "Pull GTest" OFF)
if(BUILD_TESTS)
    FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG v1.14.0
        GIT_SHALLOW TRUE
    )
    FetchContent_MakeAvailable(googletest)
    message(STATUS "✓ GTest v1.14.0")
endif()

# ── Optional: Google Benchmark (consumers enable via BUILD_BENCHMARKS)
option(BUILD_BENCHMARKS "Pull Google Benchmark" OFF)
if(BUILD_BENCHMARKS)
    FetchContent_Declare(
        benchmark
        GIT_REPOSITORY https://github.com/google/benchmark.git
        GIT_TAG v1.8.3
        GIT_SHALLOW TRUE
    )
    set(BENCHMARK_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
    set(BENCHMARK_ENABLE_INSTALL OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(benchmark)
    message(STATUS "✓ Google Benchmark v1.8.3")
endif()

# ── Install ───────────────────────────────────────────────────────
include(GNUInstallDirs)
install(TARGETS chronos_deps EXPORT chronos_deps_targets)
install(EXPORT chronos_deps_targets
        NAMESPACE chronos_deps::
        DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/chronos_deps)

message(STATUS "")
message(STATUS "chronos_deps Configuration Summary:")
message(STATUS "  Version:         ${PROJECT_VERSION}")
message(STATUS "  C++ standard:    C++${CMAKE_CXX_STANDARD}")
message(STATUS "  Build tests:     ${BUILD_TESTS}")
message(STATUS "  Build benchmarks:${BUILD_BENCHMARKS}")
message(STATUS "  Dependencies:    fpm + yaml-cpp + gflags + spdlog + nlohmann_json + simdjson")
message(STATUS "")
