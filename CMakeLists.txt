cmake_minimum_required(VERSION 3.8)
project(Souper)

set(CMAKE_MACOSX_RPATH NEW)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release CACHE STRING
      "Choose the type of build, options are: Debug Release RelWithDebInfo MinSizeRel." FORCE)
endif()

# ============================================================================
# Configurable paths for external dependencies
# ============================================================================

set(LLVM_CONFIG_EXECUTABLE "" CACHE FILEPATH "Path to llvm-config")
set(ALIVE_SRCDIR "" CACHE PATH "Alive2 source directory")
set(ALIVE_BUILDDIR "" CACHE PATH "Alive2 build directory")
set(Z3_INSTALL_DIR "" CACHE PATH "Z3 installation directory")
set(HIREDIS_INSTALL_DIR "" CACHE PATH "hiredis installation directory")
set(KLEE_INCLUDE_DIR "" CACHE PATH "KLEE include directory")
set(KLEE_LIBRARY "" CACHE FILEPATH "Path to libkleaverExpr.a")
set(USE_EXTERNAL_KLEE OFF CACHE BOOL "Use external KLEE library")

# Fallback to third_party if not provided
if(NOT LLVM_CONFIG_EXECUTABLE)
  if (NOT LLVM_BUILD_TYPE)
    set(LLVM_BUILD_TYPE ${CMAKE_BUILD_TYPE})
  endif()
  set(LLVM_CONFIG_EXECUTABLE ${CMAKE_SOURCE_DIR}/third_party/llvm-${LLVM_BUILD_TYPE}-install/bin/llvm-config)
endif()

if(NOT ALIVE_SRCDIR)
  set(ALIVE_SRCDIR "${CMAKE_SOURCE_DIR}/third_party/alive2")
endif()

if(NOT ALIVE_BUILDDIR)
  set(ALIVE_BUILDDIR "${CMAKE_SOURCE_DIR}/third_party/alive2-build")
endif()

if(NOT EXISTS ${LLVM_CONFIG_EXECUTABLE})
  message(FATAL_ERROR "llvm-config could not be found at: ${LLVM_CONFIG_EXECUTABLE}")
endif()

# ============================================================================
# LLVM Configuration
# ============================================================================
# Use find_package LLVM instead of llvm-config
find_package(LLVM 16 REQUIRED CONFIG)

message(STATUS "Found LLVM ${LLVM_PACKAGE_VERSION}")
message(STATUS "Using LLVMConfig.cmake in: ${LLVM_DIR}")

include_directories(${LLVM_INCLUDE_DIRS})
add_definitions(${LLVM_DEFINITIONS})

# Get LLVM compile flags but NOT the libraries
set(LLVM_CXXFLAGS "${LLVM_DEFINITIONS} -fno-exceptions -fno-rtti -Wno-deprecated-enum-enum-conversion -std=c++20")

# Static LLVM - link components instead of monolithic library
message(STATUS "Using LLVM components for static linking")
llvm_map_components_to_libnames(LLVM_LIBS 
  support core irreader bitreader mc mcparser option target
  asmparser profiledata coverage instrumentation
  objcarcopts transformutils analysis scalaropts instcombine
  vectorize codegen)
message(STATUS "LLVM component libraries: ${LLVM_LIBS}")

set(LLVM_INCLUDEDIR ${LLVM_INCLUDE_DIRS})
set(LLVM_BINDIR ${LLVM_TOOLS_BINARY_DIR})

# ============================================================================
# Alive2 Configuration
# ============================================================================

include_directories("${ALIVE_SRCDIR}/..")  # Parent dir for #include "alive2/..."
include_directories("${ALIVE_SRCDIR}")

find_library(ALIVE_IR ir PATHS "${ALIVE_BUILDDIR}" NO_DEFAULT_PATH REQUIRED)
find_library(ALIVE_SMT smt PATHS "${ALIVE_BUILDDIR}" NO_DEFAULT_PATH REQUIRED)
find_library(ALIVE_TOOLS tools PATHS "${ALIVE_BUILDDIR}" NO_DEFAULT_PATH REQUIRED)
find_library(ALIVE_UTIL util PATHS "${ALIVE_BUILDDIR}" NO_DEFAULT_PATH REQUIRED)

message(STATUS "Alive2 libraries found: ${ALIVE_IR}, ${ALIVE_SMT}, ${ALIVE_TOOLS}, ${ALIVE_UTIL}")

# ============================================================================
# Z3 Configuration
# ============================================================================

if(Z3_INSTALL_DIR)
  set(Z3 "${Z3_INSTALL_DIR}/bin/z3")
  set(Z3_INCLUDE_DIR "${Z3_INSTALL_DIR}/include")
  find_library(Z3_LIBRARY z3 PATHS "${Z3_INSTALL_DIR}/lib" NO_DEFAULT_PATH REQUIRED)
else()
  set(Z3 "${CMAKE_SOURCE_DIR}/third_party/z3-install/bin/z3")
  set(Z3_INCLUDE_DIR "${CMAKE_SOURCE_DIR}/third_party/z3-install/include")
  find_library(Z3_LIBRARY z3 PATHS "${CMAKE_SOURCE_DIR}/third_party/z3-install/lib" NO_DEFAULT_PATH REQUIRED)
endif()

include_directories(${Z3_INCLUDE_DIR})
message(STATUS "Z3 library: ${Z3_LIBRARY}")

set(ALIVE_LIBRARY ${ALIVE_IR} ${ALIVE_SMT} ${ALIVE_TOOLS} ${ALIVE_UTIL} ${Z3_LIBRARY})

# ============================================================================
# hiredis Configuration
# ============================================================================

if(HIREDIS_INSTALL_DIR)
  find_path(HIREDIS_INCLUDE_DIR hiredis/hiredis.h PATHS "${HIREDIS_INSTALL_DIR}/include" NO_DEFAULT_PATH REQUIRED)
  find_library(HIREDIS_LIBRARY hiredis PATHS "${HIREDIS_INSTALL_DIR}/lib" NO_DEFAULT_PATH REQUIRED)
else()
  find_path(HIREDIS_INCLUDE_DIR hiredis/hiredis.h PATHS third_party/hiredis-install/include NO_DEFAULT_PATH REQUIRED)
  find_library(HIREDIS_LIBRARY hiredis PATHS third_party/hiredis-install/lib NO_DEFAULT_PATH REQUIRED)
endif()

include_directories(${HIREDIS_INCLUDE_DIR}/hiredis)

# ============================================================================
# KLEE Configuration
# ============================================================================

if(USE_EXTERNAL_KLEE)
  if(NOT KLEE_INCLUDE_DIR OR NOT KLEE_LIBRARY)
    message(FATAL_ERROR "USE_EXTERNAL_KLEE is ON but KLEE_INCLUDE_DIR or KLEE_LIBRARY not set")
  endif()
  
  add_library(kleeExpr STATIC IMPORTED)
  set_target_properties(kleeExpr PROPERTIES
    IMPORTED_LOCATION "${KLEE_LIBRARY}"
    INTERFACE_INCLUDE_DIRECTORIES "${KLEE_INCLUDE_DIR}"
  )
  include_directories(include "${KLEE_INCLUDE_DIR}")
else()
  set(KLEE_EXPR_FILES
    third_party/klee/lib/Expr/Constraints.cpp
    third_party/klee/lib/Expr/ExprBuilder.cpp
    third_party/klee/lib/Expr/Expr.cpp
    third_party/klee/lib/Expr/ExprEvaluator.cpp
    third_party/klee/lib/Expr/ExprPPrinter.cpp
    third_party/klee/lib/Expr/ExprSMTLIBPrinter.cpp
    third_party/klee/lib/Expr/ExprUtil.cpp
    third_party/klee/lib/Expr/ExprVisitor.cpp
    third_party/klee/lib/Expr/Lexer.cpp
    third_party/klee/lib/Expr/Parser.cpp
    third_party/klee/lib/Expr/Updates.cpp
  )
  add_library(kleeExpr STATIC ${KLEE_EXPR_FILES})
  include_directories(include third_party/klee/include)
endif()

include_directories(include "${CMAKE_BINARY_DIR}/include")

# ============================================================================
# GTest Configuration - Use system GTest
# ============================================================================

set(GTEST_CXXFLAGS "-DGTEST_HAS_RTTI=0")

find_package(GTest REQUIRED)
set(GTEST_LIBS GTest::gtest_main GTest::gtest)
message(STATUS "Using system GTest: ${GTEST_LIBS}")

# ============================================================================
# Souper Libraries
# ============================================================================

set(SOUPER_EXTRACTOR_FILES
  lib/Extractor/Candidates.cpp
  lib/Extractor/ExprBuilder.cpp
  lib/Extractor/KLEEBuilder.cpp
  lib/Extractor/Solver.cpp
  include/souper/Extractor/Candidates.h
  include/souper/Extractor/ExprBuilder.h
  include/souper/Extractor/Solver.h
)

add_library(souperExtractor STATIC ${SOUPER_EXTRACTOR_FILES})

set(SOUPER_KVSTORE_FILES
  lib/KVStore/KVStore.cpp
  include/souper/KVStore/KVStore.h
)

add_library(souperKVStore STATIC ${SOUPER_KVSTORE_FILES})

set(SOUPER_INFER_FILES
  lib/Infer/InstSynthesis.cpp
  include/souper/Infer/InstSynthesis.h
  lib/Infer/ConstantSynthesis.cpp
  include/souper/Infer/ConstantSynthesis.h
  lib/Infer/EnumerativeSynthesis.cpp
  include/souper/Infer/EnumerativeSynthesis.h
  lib/Infer/AliveDriver.cpp
  include/souper/Infer/AliveDriver.h
  lib/Infer/Pruning.cpp
  include/souper/Infer/Pruning.h
  lib/Infer/Interpreter.cpp
  lib/Infer/AbstractInterpreter.cpp
  include/souper/Infer/Interpreter.h
  lib/Infer/Preconditions.cpp
  include/souper/Infer/Preconditions.h
)

add_library(souperInfer STATIC ${SOUPER_INFER_FILES})

set(SOUPER_INST_FILES
  lib/Inst/Inst.cpp
  include/souper/Inst/Inst.h
  include/souper/Inst/InstGraph.h
)

add_library(souperInst STATIC ${SOUPER_INST_FILES})

set(SOUPER_PARSER_FILES
  lib/Parser/Parser.cpp
  include/souper/Parser/Parser.h
)

add_library(souperParser STATIC ${SOUPER_PARSER_FILES})

set(SOUPER_SMTLIB2_FILES
  lib/SMTLIB2/Solver.cpp
  include/souper/SMTLIB2/Solver.h
)

add_library(souperSMTLIB2 STATIC ${SOUPER_SMTLIB2_FILES})

set(SOUPER_TOOL_FILES
  lib/Tool/CandidateMapUtils.cpp
  include/souper/Tool/CandidateMapUtils.h
  include/souper/Tool/GetSolver.h.in
)

add_library(souperTool STATIC ${SOUPER_TOOL_FILES})

set(SOUPER_CODEGEN_FILES
  lib/Codegen/Codegen.cpp
  include/souper/Codegen/Codegen.h
)

add_library(souperCodegen STATIC ${SOUPER_CODEGEN_FILES})

set(SOUPER_SOURCES
  ${SOUPER_EXTRACTOR_FILES}
  ${SOUPER_INST_FILES}
  ${SOUPER_KVSTORE_FILES}
  ${SOUPER_PARSER_FILES}
  ${SOUPER_SMTLIB2_FILES}
  ${SOUPER_TOOL_FILES}
  ${SOUPER_INFER_FILES}
  ${SOUPER_CODEGEN_FILES})

add_library(souperPass SHARED
  ${KLEE_EXPR_FILES}
  ${SOUPER_SOURCES}
  lib/Pass/Pass.cpp
)

add_library(souperPassProfileAll SHARED
  ${KLEE_EXPR_FILES}
  ${SOUPER_SOURCES}
  lib/Pass/Pass.cpp
)

target_compile_definitions(souperPassProfileAll PRIVATE DYNAMIC_PROFILE_ALL=1)

# ============================================================================
# Executables
# ============================================================================

add_executable(souper tools/souper.cpp)
add_executable(internal-solver-test tools/internal-solver-test.cpp)
add_executable(lexer-test tools/lexer-test.cpp)
add_executable(parser-test tools/parser-test.cpp)
add_executable(souper-check tools/souper-check.cpp)
add_executable(souper-interpret tools/souper-interpret.cpp)
add_executable(count-insts tools/count-insts.cpp)
add_executable(souper2llvm tools/souper2llvm.cpp)
add_executable(extractor_tests unittests/Extractor/ExtractorTests.cpp)
add_executable(inst_tests unittests/Inst/InstTests.cpp)
add_executable(parser_tests unittests/Parser/ParserTests.cpp)
add_executable(codegen_tests unittests/Codegen/CodegenTests.cpp)
add_executable(interpreter_tests 
  unittests/Interpreter/InterpreterInfra.cpp
  unittests/Interpreter/InterpreterTests.cpp)

add_executable(bulk_tests
  unittests/Interpreter/InterpreterInfra.cpp
  utils/gen-xfer-funcs/BulkTests.cpp
  utils/gen-xfer-funcs/Verification.cpp)
target_include_directories(bulk_tests PUBLIC "${CMAKE_SOURCE_DIR}/unittests/Interpreter")

# ============================================================================
# Compile Flags
# ============================================================================

set(SOUPER_LIBRARY_TARGETS
  souperExtractor souperInfer souperInst souperKVStore souperParser
  souperSMTLIB2 souperTool souperPass souperPassProfileAll souperCodegen)

set(SOUPER_EXECUTABLE_TARGETS
  souper internal-solver-test lexer-test parser-test souper-check count-insts
  souper2llvm souper-interpret)

foreach(target ${SOUPER_LIBRARY_TARGETS} ${SOUPER_EXECUTABLE_TARGETS})
  if(NOT USE_EXTERNAL_KLEE)
    list(APPEND target kleeExpr)
  endif()
  set_target_properties(${target} PROPERTIES COMPILE_FLAGS "${LLVM_CXXFLAGS}")
  target_include_directories(${target} PRIVATE "${LLVM_INCLUDEDIR}")
endforeach()

foreach(target extractor_tests inst_tests parser_tests interpreter_tests bulk_tests codegen_tests)
  set_target_properties(${target} PROPERTIES COMPILE_FLAGS "${GTEST_CXXFLAGS} ${LLVM_CXXFLAGS}")
  target_include_directories(${target} PRIVATE "${LLVM_INCLUDEDIR}" "${GTEST_INCLUDEDIR}")
endforeach()

# ============================================================================
# Linking - Static Libraries (NO LLVM_LIBS to avoid CMake target errors)
# ============================================================================

if(NOT USE_EXTERNAL_KLEE)
  # kleeExpr is built locally, doesn't need LLVM_LIBS
endif()

target_link_libraries(souperExtractor souperParser souperKVStore souperInfer souperInst kleeExpr souperCodegen)
target_link_libraries(souperInfer souperExtractor ${Z3_LIBRARY})
target_link_libraries(souperInst)
target_link_libraries(souperKVStore ${HIREDIS_LIBRARY})
target_link_libraries(souperParser souperInst ${ALIVE_LIBRARY})
target_link_libraries(souperSMTLIB2)
target_link_libraries(souperTool souperExtractor souperSMTLIB2)
target_link_libraries(souperCodegen)

# ============================================================================
# Linking - Dynamic Libraries (need LLVM for final linking)
# ============================================================================

target_link_libraries(souperPass ${PASS_LDFLAGS} ${HIREDIS_LIBRARY} ${ALIVE_LIBRARY} ${Z3_LIBRARY})
target_link_libraries(souperPassProfileAll ${PASS_LDFLAGS} ${HIREDIS_LIBRARY} ${ALIVE_LIBRARY} ${Z3_LIBRARY})

# ============================================================================
# Linking - Executables (need LLVM for final linking)
# ============================================================================

# Link libraries (without LLVM_LIBS)
target_link_libraries(souper souperExtractor souperKVStore souperParser souperSMTLIB2 souperTool kleeExpr ${HIREDIS_LIBRARY} ${ALIVE_LIBRARY} ${Z3_LIBRARY})
target_link_libraries(internal-solver-test souperSMTLIB2)
target_link_libraries(lexer-test souperParser)
target_link_libraries(parser-test souperParser)
target_link_libraries(souper-check souperTool souperExtractor souperKVStore souperSMTLIB2 souperParser ${HIREDIS_LIBRARY} ${ALIVE_LIBRARY} ${Z3_LIBRARY})
target_link_libraries(souper-interpret souperTool souperExtractor souperKVStore souperSMTLIB2 souperParser ${HIREDIS_LIBRARY} ${ALIVE_LIBRARY} ${Z3_LIBRARY})
target_link_libraries(count-insts souperParser)
target_link_libraries(souper2llvm souperParser souperCodegen)
target_link_libraries(extractor_tests souperExtractor souperParser ${GTEST_LIBS} ${ALIVE_LIBRARY})
target_link_libraries(inst_tests souperInfer souperPass souperInst souperExtractor ${GTEST_LIBS} ${ALIVE_LIBRARY})
target_link_libraries(parser_tests souperParser ${GTEST_LIBS} ${ALIVE_LIBRARY})
target_link_libraries(codegen_tests souperCodegen souperInst ${GTEST_LIBS} ${ALIVE_LIBRARY})
target_link_libraries(interpreter_tests souperInfer souperInst ${GTEST_LIBS} ${ALIVE_LIBRARY})
target_link_libraries(bulk_tests souperInfer souperInst ${GTEST_LIBS} ${ALIVE_LIBRARY} ${Z3_LIBRARY})

# Link all executables and shared libraries to LLVM
foreach(target souperPass souperPassProfileAll souper internal-solver-test lexer-test parser-test 
               souper-check souper-interpret count-insts souper2llvm extractor_tests inst_tests 
               parser_tests codegen_tests interpreter_tests bulk_tests)
  target_link_libraries(${target} ${LLVM_LIBS})
endforeach()


# ============================================================================
# Configuration Files
# ============================================================================

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/gen-xfer-funcs/run_n.pl.in
  ${CMAKE_BINARY_DIR}/utils/gen-xfer-funcs/run_n.pl
  @ONLY
)

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/gen-xfer-funcs/gen_xfer.pl.in
  ${CMAKE_BINARY_DIR}/utils/gen-xfer-funcs/gen_xfer.pl
  @ONLY
)

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/gen-xfer-funcs/compile.sh.in
  ${CMAKE_BINARY_DIR}/utils/gen-xfer-funcs/compile.sh
  @ONLY
)

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/gen-xfer-funcs/funcs.h
  ${CMAKE_BINARY_DIR}/utils/gen-xfer-funcs/funcs.h
  COPYONLY
)

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/gen-xfer-funcs/look_n.pl
  ${CMAKE_BINARY_DIR}/utils/gen-xfer-funcs/look_n.pl
  COPYONLY
)

set(TEST_SYNTHESIS "ON" CACHE STRING "Enable additional, computationally intensive synthesis tests")
set(TEST_LONG_DURATION_SYNTHESIS "" CACHE STRING "Enable long duration (> 10 min) synthesis tests")

configure_file(
  ${CMAKE_SOURCE_DIR}/test/lit.site.cfg.in
  ${CMAKE_BINARY_DIR}/test/lit.site.cfg
)

configure_file(
  ${CMAKE_SOURCE_DIR}/utils/run_lit.in
  ${CMAKE_BINARY_DIR}/run_lit
)

configure_file(
  ${CMAKE_SOURCE_DIR}/tools/gdbprinter.py
  ${CMAKE_BINARY_DIR}/souper-check-gdb.py
)

add_library(profileRuntime STATIC runtime/souperPassProfile.c)

set(SOUPER_PASS ${CMAKE_BINARY_DIR}/${CMAKE_SHARED_LIBRARY_PREFIX}souperPass${CMAKE_SHARED_LIBRARY_SUFFIX})
set(SOUPER_PASS_PROFILE_ALL ${CMAKE_BINARY_DIR}/${CMAKE_SHARED_LIBRARY_PREFIX}souperPassProfileAll${CMAKE_SHARED_LIBRARY_SUFFIX})
set(PROFILE_LIBRARY ${CMAKE_BINARY_DIR}/${CMAKE_STATIC_LIBRARY_PREFIX}profileRuntime${CMAKE_STATIC_LIBRARY_SUFFIX})

configure_file(${CMAKE_SOURCE_DIR}/utils/compare_pruning_output.in ${CMAKE_BINARY_DIR}/compare_pruning_output @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/reduce.in ${CMAKE_BINARY_DIR}/reduce @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/cache_dump.in ${CMAKE_BINARY_DIR}/cache_dump @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/cache_dfa.in ${CMAKE_BINARY_DIR}/cache_dfa @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/cache_import.in ${CMAKE_BINARY_DIR}/cache_import @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/cache_infer.in ${CMAKE_BINARY_DIR}/cache_infer @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/py_souper2llvm.in ${CMAKE_BINARY_DIR}/py_souper2llvm @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/include/souper/Tool/GetSolver.h.in ${CMAKE_BINARY_DIR}/include/souper/Tool/GetSolver.h @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/include/souper/KVStore/KVSocket.h.in ${CMAKE_BINARY_DIR}/include/souper/KVStore/KVSocket.h @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/redis-unix-socket.conf.in ${CMAKE_BINARY_DIR}/redis-unix-socket.conf @ONLY)

configure_file(${CMAKE_SOURCE_DIR}/utils/sclang.in ${CMAKE_BINARY_DIR}/sclang @ONLY)
configure_file(${CMAKE_SOURCE_DIR}/utils/sclang.in ${CMAKE_BINARY_DIR}/sclang++ @ONLY)

add_custom_target(check
  COMMAND ${CMAKE_BINARY_DIR}/run_lit
  DEPENDS extractor_tests inst_tests parser-test parser_tests profileRuntime souper souper-check souper-interpret souperPass souper2llvm souperPassProfileAll count-insts interpreter_tests bulk_tests codegen_tests
  USES_TERMINAL)

string(REPLACE "-DNDEBUG" "" CMAKE_CXX_FLAGS_RELEASE "${CMAKE_CXX_FLAGS_RELEASE}")

add_subdirectory(docs)
