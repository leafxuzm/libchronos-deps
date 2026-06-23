cmake_minimum_required(VERSION 3.20)
project(chronos_deps VERSION 1.0.0 LANGUAGES CXX
        DESCRIPTION "Third-party dependency aggregation for Chronos HFT platform")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# ── Dependency cache ──────────────────────────────────────────────
set(FETCHCONTENT_BASE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/_deps_cache"
    CACHE PATH "FetchContent base directory")

# CMake 4.x dropped support for cmake_minimum_required < 3.5.
set(CMAKE_POLICY_VERSION_MINIMUM 3.5)

include(FetchContent)

# ── Helper: prefer cached source, then FetchContent ───────────────
macro(chronos_cached_or_fetch name)
    set(src_dir "${FETCHCONTENT_BASE_DIR}/${name}-src")
    if(EXISTS "${src_dir}" AND EXISTS "${src_dir}/.git")
        set(FETCHCONTENT_SOURCE_DIR_${name} "${src_dir}"
            CACHE PATH "Pre-populated ${name} source" FORCE)
        message(STATUS "Using cached ${name}: ${src_dir}")
    endif()
endmacro()

# ── fpm: Fixed Point Math (header-only) ───────────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/fpm-src/include")
    add_library(fpm INTERFACE)
    target_include_directories(fpm SYSTEM INTERFACE ${FETCHCONTENT_BASE_DIR}/fpm-src/include)
else()
    FetchContent_Declare(fpm
        GIT_REPOSITORY https://github.com/MikeLankamp/fpm.git
        GIT_TAG v1.1.0
        GIT_SHALLOW TRUE)
    FetchContent_GetProperties(fpm)
    if(NOT fpm_POPULATED)
        FetchContent_Populate(fpm)
    endif()
    add_library(fpm INTERFACE)
    target_include_directories(fpm SYSTEM INTERFACE ${fpm_SOURCE_DIR}/include)
endif()
message(STATUS "✓ fpm v1.1.0")

# ── yaml-cpp: YAML config parsing ─────────────────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/yaml-cpp-src/CMakeLists.txt")
    set(YAML_CPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(YAML_CPP_BUILD_TOOLS OFF CACHE BOOL "" FORCE)
    set(YAML_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
    add_subdirectory(${FETCHCONTENT_BASE_DIR}/yaml-cpp-src ${FETCHCONTENT_BASE_DIR}/yaml-cpp-build)
else()
    FetchContent_Declare(yaml-cpp
        GIT_REPOSITORY https://github.com/jbeder/yaml-cpp.git
        GIT_TAG 0.8.0
        GIT_SHALLOW TRUE)
    set(YAML_CPP_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(YAML_CPP_BUILD_TOOLS OFF CACHE BOOL "" FORCE)
    set(YAML_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(yaml-cpp)
endif()
message(STATUS "✓ yaml-cpp 0.8.0")

# ── gflags: CLI flag parsing ──────────────────────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/gflags-src/CMakeLists.txt")
    set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_STATIC_LIBS ON CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_TESTING OFF CACHE BOOL "" FORCE)
    set(GFLAGS_INSTALL OFF CACHE BOOL "" FORCE)
    add_subdirectory(${FETCHCONTENT_BASE_DIR}/gflags-src ${FETCHCONTENT_BASE_DIR}/gflags-build)
else()
    FetchContent_Declare(gflags
        GIT_REPOSITORY https://github.com/gflags/gflags.git
        GIT_TAG v2.2.2
        GIT_SHALLOW TRUE)
    set(BUILD_TESTING OFF CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_SHARED_LIBS OFF CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_STATIC_LIBS ON CACHE BOOL "" FORCE)
    set(GFLAGS_BUILD_TESTING OFF CACHE BOOL "" FORCE)
    set(GFLAGS_INSTALL OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(gflags)
endif()
message(STATUS "✓ gflags v2.2.2")

# ── spdlog: structured logging ────────────────────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/spdlog-src/CMakeLists.txt")
    set(SPDLOG_BUILD_SHARED OFF CACHE BOOL "" FORCE)
    set(SPDLOG_BUILD_EXAMPLE OFF CACHE BOOL "" FORCE)
    set(SPDLOG_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    add_subdirectory(${FETCHCONTENT_BASE_DIR}/spdlog-src ${FETCHCONTENT_BASE_DIR}/spdlog-build)
else()
    FetchContent_Declare(spdlog
        GIT_REPOSITORY https://github.com/gabime/spdlog.git
        GIT_TAG v1.14.1
        GIT_SHALLOW TRUE)
    set(SPDLOG_BUILD_SHARED OFF CACHE BOOL "" FORCE)
    set(SPDLOG_BUILD_EXAMPLE OFF CACHE BOOL "" FORCE)
    set(SPDLOG_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(spdlog)
endif()
message(STATUS "✓ spdlog v1.14.1")

# ── nlohmann_json: JSON for API responses ─────────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/nlohmann_json-src/CMakeLists.txt")
    add_subdirectory(${FETCHCONTENT_BASE_DIR}/nlohmann_json-src ${FETCHCONTENT_BASE_DIR}/nlohmann_json-build)
else()
    FetchContent_Declare(nlohmann_json
        GIT_REPOSITORY https://github.com/nlohmann/json.git
        GIT_TAG v3.11.3
        GIT_SHALLOW TRUE)
    FetchContent_MakeAvailable(nlohmann_json)
endif()
message(STATUS "✓ nlohmann_json v3.11.3")

# ── simdjson: SIMD-accelerated JSON parsing ───────────────────────
if(EXISTS "${FETCHCONTENT_BASE_DIR}/simdjson-src/CMakeLists.txt")
    set(SIMDJSON_DEVELOPER_MODE OFF CACHE BOOL "" FORCE)
    add_subdirectory(${FETCHCONTENT_BASE_DIR}/simdjson-src ${FETCHCONTENT_BASE_DIR}/simdjson-build)
else()
    FetchContent_Declare(simdjson
        GIT_REPOSITORY https://github.com/simdjson/simdjson.git
        GIT_TAG v3.10.1
        GIT_SHALLOW TRUE)
    set(SIMDJSON_DEVELOPER_MODE OFF CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(simdjson)
endif()
message(STATUS "✓ simdjson v3.10.1")

# ── ZeroMQ ────────────────────────────────────────────────────────
# Prefer FetchContent; fall back to system package.
chronos_cached_or_fetch(libzmq)
if(FETCHCONTENT_SOURCE_DIR_libzmq OR NOT ZMQ_FOUND)
    FetchContent_Declare(libzmq
        GIT_REPOSITORY https://github.com/zeromq/libzmq.git
        GIT_TAG v4.3.5
        GIT_SHALLOW TRUE)
    # Suppress tests, examples, and draft APIs
    set(ZMQ_BUILD_TESTS OFF CACHE BOOL "" FORCE)
    set(BUILD_STATIC ON CACHE BOOL "" FORCE)
    set(BUILD_SHARED OFF CACHE BOOL "" FORCE)
    set(ENABLE_DRAFTS OFF CACHE BOOL "" FORCE)
    set(ENABLE_CURVE ON CACHE BOOL "" FORCE)
    FetchContent_MakeAvailable(libzmq)
    set(ZMQ_TARGET libzmq-static)
    set(ZMQ_INCLUDE_DIRS "${libzmq_SOURCE_DIR}/include" CACHE INTERNAL "")
    message(STATUS "✓ libzmq v4.3.5 (FetchContent)")
else()
    # System fallback
    find_package(PkgConfig)
    if(PkgConfig_FOUND)
        pkg_check_modules(ZMQ libzmq)
    endif()
    if(NOT ZMQ_FOUND)
        find_package(ZeroMQ)
    endif()
    if(ZMQ_FOUND)
        add_library(libzmq_external INTERFACE)
        target_include_directories(libzmq_external INTERFACE ${ZMQ_INCLUDE_DIRS})
        target_link_libraries(libzmq_external INTERFACE ${ZMQ_LIBRARIES})
        set(ZMQ_TARGET libzmq_external)
        message(STATUS "✓ libzmq (system package)")
    endif()
endif()

# ── Boost (header-only: Asio + Beast) ─────────────────────────────
# Boost.Asio + Beast are header-only (no compiled libraries needed).
# FetchContent of the full boost superproject with 200+ submodules is
# impractical (~300 MB, ~30 min). We support two paths:
#   1. Pre-populated cache (offline/CI) — if _deps_cache/boost-src
#      already has submodules initialised, use it directly.
#   2. System package (default) — find_package(Boost).
chronos_cached_or_fetch(boost)
if(FETCHCONTENT_SOURCE_DIR_boost AND EXISTS "${FETCHCONTENT_SOURCE_DIR_boost}/libs/asio/include")
    file(GLOB boost_include_dirs LIST_DIRECTORIES true
        "${FETCHCONTENT_SOURCE_DIR_boost}/libs/*/include")
    add_library(boost_headers INTERFACE)
    target_include_directories(boost_headers INTERFACE ${boost_include_dirs})
    message(STATUS "✓ Boost headers (cached)")
else()
    find_package(Boost REQUIRED)
    add_library(boost_headers INTERFACE)
    target_include_directories(boost_headers INTERFACE ${Boost_INCLUDE_DIRS})
    message(STATUS "✓ Boost headers (system package)")
endif()

# ── OpenSSL — kept as system dependency ───────────────────────────
# OpenSSL uses a Perl-based Configure script, not CMake.  FetchContent
# is impractical here.  OpenSSL is a ubiquitous system package
# (brew install openssl, apt install libssl-dev, etc.).
find_package(OpenSSL REQUIRED)
message(STATUS "✓ OpenSSL (system package)")

# ── Aggregate INTERFACE target ────────────────────────────────────
add_library(chronos_deps INTERFACE)
target_link_libraries(chronos_deps INTERFACE
    fpm
    yaml-cpp
    gflags
    spdlog::spdlog
    nlohmann_json::nlohmann_json
    simdjson::simdjson
    boost_headers
    OpenSSL::SSL
    OpenSSL::Crypto
)
if(ZMQ_TARGET)
    target_link_libraries(chronos_deps INTERFACE ${ZMQ_TARGET})
endif()

# System threading
find_package(Threads REQUIRED)
target_link_libraries(chronos_deps INTERFACE Threads::Threads)

# ── Optional: Google Test ─────────────────────────────────────────
option(BUILD_TESTS "Pull GTest" OFF)
if(BUILD_TESTS)
    if(EXISTS "${FETCHCONTENT_BASE_DIR}/googletest-src")
        add_subdirectory(${FETCHCONTENT_BASE_DIR}/googletest-src ${FETCHCONTENT_BASE_DIR}/googletest-build)
    else()
        FetchContent_Declare(googletest
            GIT_REPOSITORY https://github.com/google/googletest.git
            GIT_TAG v1.14.0
            GIT_SHALLOW TRUE)
        FetchContent_MakeAvailable(googletest)
    endif()
    message(STATUS "✓ GTest v1.14.0")

    # RapidCheck — property-based testing (one test file needs it)
    if(EXISTS "${FETCHCONTENT_BASE_DIR}/rapidcheck-src")
        add_subdirectory(${FETCHCONTENT_BASE_DIR}/rapidcheck-src ${FETCHCONTENT_BASE_DIR}/rapidcheck-build)
    else()
        FetchContent_Declare(rapidcheck
            GIT_REPOSITORY https://github.com/emil-e/rapidcheck.git
            GIT_SHALLOW TRUE)
        FetchContent_MakeAvailable(rapidcheck)
    endif()
    message(STATUS "✓ RapidCheck (property-based testing)")
endif()

# ── Optional: Google Benchmark ────────────────────────────────────
option(BUILD_BENCHMARKS "Pull Google Benchmark" OFF)
if(BUILD_BENCHMARKS)
    if(EXISTS "${FETCHCONTENT_BASE_DIR}/benchmark-src")
        set(BENCHMARK_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
        set(BENCHMARK_ENABLE_INSTALL OFF CACHE BOOL "" FORCE)
        add_subdirectory(${FETCHCONTENT_BASE_DIR}/benchmark-src ${FETCHCONTENT_BASE_DIR}/benchmark-build)
    else()
        FetchContent_Declare(benchmark
            GIT_REPOSITORY https://github.com/google/benchmark.git
            GIT_TAG v1.8.3
            GIT_SHALLOW TRUE)
        set(BENCHMARK_ENABLE_TESTING OFF CACHE BOOL "" FORCE)
        set(BENCHMARK_ENABLE_INSTALL OFF CACHE BOOL "" FORCE)
        FetchContent_MakeAvailable(benchmark)
    endif()
    message(STATUS "✓ Google Benchmark v1.8.3")
endif()

# ── Configuration summary ─────────────────────────────────────────
message(STATUS "")
message(STATUS "chronos_deps Configuration Summary:")
message(STATUS "  Version:         ${PROJECT_VERSION}")
message(STATUS "  C++ standard:    C++${CMAKE_CXX_STANDARD}")
message(STATUS "  Build tests:     ${BUILD_TESTS}")
message(STATUS "  Build benchmarks:${BUILD_BENCHMARKS}")
message(STATUS "  Dependencies:    fpm + yaml-cpp + gflags + spdlog")
message(STATUS "                   + nlohmann_json + simdjson")
message(STATUS "                   + libzmq + boost_headers + OpenSSL")
message(STATUS "")
