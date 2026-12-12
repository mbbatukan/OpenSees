#==============================================================================
#
#        OpenSees -- Open System For Earthquake Engineering Simulation
#                Pacific Earthquake Engineering Research Center
#
#     (c) Copyright 1999-2021 The Regents of the University of California
#                             All Rights Reserved
# (Copyright and Disclaimer @ http://www.berkeley.edu/OpenSees/copyright.html)
#
#------------------------------------------------------------------------------
#
# Major sections:
# - General Setup
# - External Libreries (Conan or User supplied paths)
# - Libraries
# - Executables
# - Option Application
#
#==============================================================================

cmake_minimum_required(VERSION 3.16)
project(OpenSeesFramework LANGUAGES C CXX Fortran)


set(CMAKE_DISABLE_IN_SOURCE_BUILD ON)
set(OPS_EXTERN_SOURCE_DIR "${PROJECT_SOURCE_DIR}/OTHER/")
set(OPS_EXTERNALS_DIR "${PROJECT_SOURCE_DIR}/OTHER/")
set(OPS_BUNDLED_DIR "${PROJECT_SOURCE_DIR}/OTHER/")
set(OPS_SRC_DIR "${PROJECT_SOURCE_DIR}/SRC/")

set(CMAKE_MODULE_PATH "${CMAKE_MODULE_PATH}" "${PROJECT_SOURCE_DIR}/cmake/cmake")
include(OpenSeesFunctions)

# include user config
include(${PROJECT_SOURCE_DIR}/Conf.cmake)

#
# for ubuntu this has to be before the Compiler SPECIFIC stuff below .. go figure!
#

find_package(MPI)



#cmake -DCMAKE_RULE_MESSAGES:BOOL=OFF -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON .

#
# Compiler SPECIFIC
#



if ("${CMAKE_CXX_COMPILER_ID}" MATCHES "Clang")
 MESSAGE("STATUS" "COMPILER: Clang (macOS Configuration)")

 set(CMAKE_OSX_DEPLOYMENT_TARGET "15.0")

 # 1. Ask gfortran for the absolute path to the shared (.dylib) runtime files
 execute_process(COMMAND gfortran --print-file-name=libgfortran.5.dylib OUTPUT_VARIABLE GF_SHARED OUTPUT_STRIP_TRAILING_WHITESPACE)
 execute_process(COMMAND gfortran --print-file-name=libquadmath.0.dylib OUTPUT_VARIABLE QM_SHARED OUTPUT_STRIP_TRAILING_WHITESPACE)
 execute_process(COMMAND gfortran --print-file-name=libgcc_s.1.1.dylib OUTPUT_VARIABLE GCC_SHARED OUTPUT_STRIP_TRAILING_WHITESPACE)

 # Fallback to MacPorts libgcc if --print-file-name does not return an existing path
 if (NOT EXISTS "${GF_SHARED}" AND EXISTS "/opt/local/lib/libgcc/libgfortran.5.dylib")
  set(GF_SHARED "/opt/local/lib/libgcc/libgfortran.5.dylib")
 endif()
 if (NOT EXISTS "${QM_SHARED}" AND EXISTS "/opt/local/lib/libgcc/libquadmath.0.dylib")
  set(QM_SHARED "/opt/local/lib/libgcc/libquadmath.0.dylib")
 endif()
 if (NOT EXISTS "${GCC_SHARED}" AND EXISTS "/opt/local/lib/libgcc/libgcc_s.1.1.dylib")
  set(GCC_SHARED "/opt/local/lib/libgcc/libgcc_s.1.1.dylib")
 endif()

 # 2. CLEAR THE IMPLICIT DYNAMIC FLAGS & SET MACOS LINKER FLAGS
 set(CMAKE_Fortran_IMPLICIT_LINK_LIBRARIES "")
 set(CMAKE_Fortran_IMPLICIT_LINK_DIRECTORIES "")
 set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -Wl,-rpath,@loader_path/libs -Wl,-headerpad_max_install_names -Wl,-undefined,dynamic_lookup")
 set(CMAKE_MODULE_LINKER_FLAGS "${CMAKE_MODULE_LINKER_FLAGS} -Wl,-rpath,@loader_path/libs -Wl,-headerpad_max_install_names -Wl,-undefined,dynamic_lookup")

 # 3. Link against the shared runtime libraries so OpenSeesPy, MUMPS, ScaLAPACK, and OpenBLAS share one runtime
 if (EXISTS "${GF_SHARED}" AND EXISTS "${QM_SHARED}" AND EXISTS "${GCC_SHARED}")
  link_libraries("${GF_SHARED}" "${QM_SHARED}" "${GCC_SHARED}")
 else()
  message(WARNING "Could not locate all shared GCC/Fortran runtime libraries: GF=${GF_SHARED}, QM=${QM_SHARED}, GCC=${GCC_SHARED}")
 endif()

elseif ("${CMAKE_CXX_COMPILER_ID}" MATCHES "GNU")

 # set(CMAKE_FIND_LIBRARY_SUFFIXES ".so")
 set(BUILD_SHARED_LIBS OFF)
 # set(CMAKE_EXE_LINKER_FLAGS "-static")
 add_compile_options(-fPIC)
 set(CMAKE_POSITION_INDEPENDENT_CODE ON)
 set(CMAKE_EXE_LINKER_FLAGS "-static-libgcc -static-libstdc++")
 MESSAGE("COMPILER: GNU")

elseif ("${CMAKE_CXX_COMPILER_ID}" MATCHES "Intel")
 MESSAGE("COMPILER: Intel")
 add_compile_options(-fPIC)

elseif ("${CMAKE_CXX_COMPILER_ID}" MATCHES "MSVC")
 MESSAGE("COMPILER: MSVC")
 set(CMAKE_FIND_LIBRARY_SUFFIXES ".lib")
 set(BUILD_SHARED_LIBS OFF)
 set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded")
else()
  MESSAGE("COMPILER: UKNOWN COMPILER ${CMAKE_CXX_COMPILER_ID}")
endif()


#
# external packages
#

add_library(OPS_External_packages INTERFACE)
add_library(OPS_OS_Specific_libs INTERFACE)

#
# Conan (manages external dependencies for a typical build)
#

MESSAGE("${CMAKE_BINARY_DIR}")


if(CONAN_EXPORTED)
    message(STATUS "USING CONAN (via Transparent Integration)")
    set(USING_CONAN TRUE)
else()
    message(STATUS "NOT USING CONAN (System Search)")
    include(OpenSeesFunctions) # Your custom logic
endif()

find_package(ZLIB REQUIRED)
find_package(HDF5 REQUIRED)
find_package(TCL REQUIRED)

if(TARGET tcl::tcl)
	  
    message(STATUS "Found tcl::tcl target")
    include_directories(${TCL_INCLUDE_DIR})
    if (TCL_INCLUDE_DIR)
        find_file(TCL_INIT_FILE init.tcl
    	    PATHS 
            "${TCL_INCLUDE_DIR}/../lib"
            "${TCL_INCLUDE_DIR}/../lib/tcl8.6"
            NO_DEFAULT_PATH
    	)
     endif()

    if(TCL_INIT_FILE)
        message(STATUS "Confirmed TCL_INIT_FILE at: ${TCL_INIT_FILE}")
    else()
        message(WARNING "init.tcl not found automatically. Check your Tcl installation structure.")
    endif()

  else()
  
    # This is where Stampede3 usually lands. 
    # We manually create the lowercase target so the linker is happy.
    if(TCL_FOUND AND NOT TARGET tcl::tcl)
        add_library(tcl::tcl UNKNOWN IMPORTED)
        set_target_properties(tcl::tcl PROPERTIES
            IMPORTED_LOCATION "${TCL_LIBRARY}"
            INTERFACE_INCLUDE_DIRECTORIES "${TCL_INCLUDE_PATH}"
        )
    endif()

    set(TCL_LIBRARIES tcl::tcl)
    include_directories(${TCL_INCLUDE_PATH})
    
    # Use the actual library path found to find init.tcl
    get_filename_component(TCL_LIB_DIR "${TCL_LIBRARY}" DIRECTORY)
    get_filename_component(TCL_INIT_FILE "${TCL_LIB_DIR}/tcl8.6/init.tcl" ABSOLUTE)

    message(STATUS "2 TCL_INIT_FILE at ${TCL_INIT_FILE}")
endif()

message(STATUS "3 TCL_INIT_FILE at ${TCL_INIT_FILE}")


find_package(Eigen3 REQUIRED)

if(TARGET Eigen3::Eigen)
    # This pulls the include directory directly from the target object
    get_target_property(EIGEN_INC Eigen3::Eigen INTERFACE_INCLUDE_DIRECTORIES)
    include_directories(${EIGEN_INC})
endif()


#
# add git log tag
#

find_package(Git QUIET)

if(GIT_FOUND)
    execute_process(
        COMMAND ${GIT_EXECUTABLE} log -1 --format=%H
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        OUTPUT_VARIABLE GIT_VERSION
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )
else()
    set(GIT_VERSION "unknown")
endif()

# Pass this to your code as a preprocessor definition
add_definitions(-DOPENSEES_VERSION="${GIT_VERSION}")


#
# define user-selectable options for end target
#

set_property(CACHE OPS_FINAL_TARGET PROPERTY STRINGS
    G3 OpenSees OpenSeesMP OpenSeesSP OpenSeesPy)

#
# OS Configuration:
#  defines: compile flags & user supplied paths and includes if not using conan
#

if(CMAKE_SYSTEM_NAME STREQUAL "Linux")
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
  add_compile_definitions(_LINUX _UNIX _TCL85)
  if (NOT_USING_CONAN)
    include(OpenSeesDependenciesUnix)
  endif()
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  set(OPS_Use_Graphics_Option None)
  set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fPIC")
  add_compile_definitions(_LINUX _UNIX _TCL85)
  if (NOT_USING_CONAN)
    include(OpenSeesDependenciesUnix)
  endif()
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Windows")
    target_link_libraries(OPS_OS_Specific_libs INTERFACE wsock32 ws2_32)
    add_compile_definitions(_WIN32 _TCL85)
  if (NOT_USING_CONAN)
    include(OpenSeesDependenciesWin)
  endif()
endif()

#==============================================================================
#                            General Setup
#
#==============================================================================
#----------------------------------------------------------------
# Compilers
#----------------------------------------------------------------

# Fortran
#--------------------------------------
enable_language(Fortran)

# C++
#--------------------------------------

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_C_STANDARD 11)
set(CMAKE_FORTRAN_STANDARD 08)

set(CMAKE_CXX_ARCHIVE_CREATE "<CMAKE_AR> cqls <TARGET> <LINK_FLAGS> <OBJECTS>")

#----------------------------------------------------------------
# Global Includes
#----------------------------------------------------------------

include_directories(
  ${OPS_SRC_DIR}
  ${OPS_SRC_DIR}/matrix
  ${OPS_SRC_DIR}/handler
  ${OPS_SRC_DIR}/database
  ${OPS_SRC_DIR}/element
  ${OPS_SRC_DIR}/element/forceBeamColumn
  ${OPS_SRC_DIR}/element/nonlinearBeamColumn/matrixutil
  ${OPS_SRC_DIR}/coordTransformation
  ${OPS_SRC_DIR}/damping
  ${OPS_SRC_DIR}/tagged
  ${OPS_SRC_DIR}/tagged/storage
  ${OPS_SRC_DIR}/recorder
  ${OPS_SRC_DIR}/renderer
  ${OPS_SRC_DIR}/damage
  ${OPS_SRC_DIR}/recorder/response
  ${OPS_SRC_DIR}/material
  ${OPS_SRC_DIR}/material/section
  ${OPS_SRC_DIR}/material/uniaxial
  ${OPS_SRC_DIR}/material/nD
  ${OPS_SRC_DIR}/graph/graph
  ${OPS_SRC_DIR}/graph/numberer
  ${OPS_SRC_DIR}/graph/partitioner
  ${OPS_SRC_DIR}/domain/component
  ${OPS_SRC_DIR}/domain/domain
  ${OPS_SRC_DIR}/domain/subdomain
  ${OPS_SRC_DIR}/domain/load
  ${OPS_SRC_DIR}/domain/loadBalancer
  ${OPS_SRC_DIR}/domain/pattern
  ${OPS_SRC_DIR}/domain/groundMotion
  ${OPS_SRC_DIR}/domain/node
  ${OPS_SRC_DIR}/domain/constraints
  ${OPS_SRC_DIR}/domain/region
  ${OPS_SRC_DIR}/analysis/algorithm
  ${OPS_SRC_DIR}/analysis/dof_grp
  ${OPS_SRC_DIR}/analysis/fe_ele
  ${OPS_SRC_DIR}/analysis/algorithm/equiSolnAlgo
  ${OPS_SRC_DIR}/analysis/algorithm/eigenAlgo
  ${OPS_SRC_DIR}/analysis/algorithm/domainDecompAlgo
  ${OPS_SRC_DIR}/analysis/analysis
  ${OPS_SRC_DIR}/analysis/integrator
  ${OPS_SRC_DIR}/analysis/handler
  ${OPS_SRC_DIR}/analysis/numberer
  ${OPS_SRC_DIR}/analysis/model
  ${OPS_SRC_DIR}/convergenceTest
  ${OPS_SRC_DIR}/modelbuilder
  ${OPS_SRC_DIR}/system_of_eqn
  ${OPS_SRC_DIR}/system_of_eqn/linearSOE
  ${OPS_SRC_DIR}/system_of_eqn/eigenSOE
  ${OPS_SRC_DIR}/actor/actor
  ${OPS_SRC_DIR}/actor/channel
  ${OPS_SRC_DIR}/actor/objectBroker
  ${OPS_SRC_DIR}/actor/message
  ${OPS_BUNDLED_DIR}/eigenAPI
)

# TODO: Temporary fix; include all directories with .h files through glob
file(GLOB_RECURSE ops_include_files CONFIGURE_DEPENDS
    ${OPS_SRC_DIR}/*.h
    ${OPS_BUNDLED_DIR}/*.h
)
list(FILTER ops_include_files EXCLUDE REGEX ".*/OTHER/(METIS|MUMPS)/.*")
set(OPS_INCLUDE_DIRS "")
foreach(filepath ${ops_include_files})
    get_filename_component(dir_path ${filepath} PATH)
    set(OPS_INCLUDE_DIRS ${OPS_INCLUDE_DIRS} ${dir_path})
endforeach()
list(REMOVE_DUPLICATES OPS_INCLUDE_DIRS)

include_directories(${OPS_INCLUDE_DIRS})
# end TODO

# Update OPS_VERSION and OPS_PYVERSION using the base version from SRC/OPS_Globals.h
set(_globals_file "${CMAKE_SOURCE_DIR}/SRC/OPS_Globals.h")
set(_pywrapper_file "${CMAKE_SOURCE_DIR}/SRC/interpreter/PythonWrapper.cpp")

string(TIMESTAMP _ops_today "%Y.%m.%d")
set(_ops_git_hash "unknown")
find_package(Git QUIET)
if(GIT_FOUND)
  execute_process(
    COMMAND "${GIT_EXECUTABLE}" rev-parse --short HEAD
    WORKING_DIRECTORY "${CMAKE_SOURCE_DIR}"
    OUTPUT_VARIABLE _git_out
    RESULT_VARIABLE _git_res
    OUTPUT_STRIP_TRAILING_WHITESPACE
    ERROR_QUIET
  )
  if(_git_res EQUAL 0 AND NOT "${_git_out}" STREQUAL "")
    set(_ops_git_hash "${_git_out}")
  endif()
endif()

set(_ops_ver_base "unknown")
if(EXISTS "${_globals_file}")
  file(READ "${_globals_file}" _globals_content)
  if(_globals_content MATCHES "#define[ \t]+OPS_VERSION[ \t]+\"([^\"]+)\"")
    set(_ops_ver_raw "${CMAKE_MATCH_1}")
    # Strip any previously appended "-YYYY.MM.DD-<hash/unknown>" suffix
    string(REGEX REPLACE "-[0-9]{4}\\.[0-9]{2}\\.[0-9]{2}-[A-Za-z0-9_]+$" "" _ops_ver_base "${_ops_ver_raw}")
  else()
    message(WARNING "[OPS-VERSION] Could not find OPS_VERSION macro in SRC/OPS_Globals.h")
  endif()
endif()

set(_ops_new_version "${_ops_ver_base}-${_ops_today}-${_ops_git_hash}")

# 1. Update OPS_VERSION in SRC/OPS_Globals.h
if(EXISTS "${_globals_file}" AND NOT "${_ops_ver_base}" STREQUAL "unknown")
  if(NOT DEFINED _globals_content)
    file(READ "${_globals_file}" _globals_content)
  endif()
  string(REGEX REPLACE
    "(#define[ \t]+OPS_VERSION[ \t]+\")[^\"]*(\")"
    "\\1${_ops_new_version}\\2"
    _globals_updated
    "${_globals_content}"
  )
  if(NOT "${_globals_updated}" STREQUAL "${_globals_content}")
    file(WRITE "${_globals_file}" "${_globals_updated}")
    message(STATUS "[OPS-VERSION] Updated OPS_VERSION to \"${_ops_new_version}\" in SRC/OPS_Globals.h")
  else()
    message(STATUS "[OPS-VERSION] OPS_VERSION already \"${_ops_new_version}\" in SRC/OPS_Globals.h")
  endif()
endif()

# 2. Update OPS_PYVERSION in SRC/interpreter/PythonWrapper.cpp to the same version string
if(EXISTS "${_pywrapper_file}")
  file(READ "${_pywrapper_file}" _pywrapper_content)
  if(_pywrapper_content MATCHES "#define[ \t]+OPS_PYVERSION[ \t]+\"[^\"]*\"")
    string(REGEX REPLACE
      "(#define[ \t]+OPS_PYVERSION[ \t]+\")[^\"]*(\")"
      "\\1${_ops_new_version}\\2"
      _pywrapper_updated
      "${_pywrapper_content}"
    )
    if(NOT "${_pywrapper_updated}" STREQUAL "${_pywrapper_content}")
      file(WRITE "${_pywrapper_file}" "${_pywrapper_updated}")
      message(STATUS "[OPS-VERSION] Updated OPS_PYVERSION to \"${_ops_new_version}\" in SRC/interpreter/PythonWrapper.cpp")
    else()
      message(STATUS "[OPS-VERSION] OPS_PYVERSION already \"${_ops_new_version}\" in SRC/interpreter/PythonWrapper.cpp")
    endif()
  else()
    message(WARNING "[OPS-VERSION] Could not find OPS_PYVERSION macro in SRC/interpreter/PythonWrapper.cpp")
  endif()
endif()

# ##############################################################
#
# NUMERICAL and OpenSees LIBRARIES
#
# ##############################################################

#
# NUMERICAL LIBRARIES
#

add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/SuperLU_5.1.1")
set (SUPERLU_LIBRARIES SUPERLU)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/UMFPACK")
set (UMFPACK_LIBRARIES UMFPACK)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/AMD")
set (AMD_LIBRARIES AMD)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/ARPACK")
set (ARPACK_LIBRARIES ARPACK)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/CSPARSE")
set (CSPARSE_LIBRARIES CSPARSE)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/ITPACK")
set (ITPACK_LIBRARIES ITPACK)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/tetgen1.4.3")
set (TETGEN_LIBRARIES tet)
add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/Triangle")
set (TRIANGLE_LIBRARIES triangle)


if (NOT DEFINED LAPACK_LIBRARIES)
   find_package(LAPACK)
else()
   set (LAPACK_FOUND TRUE CACHE BOOL "providing own lapack lib")
endif()

if (NOT DEFINED Python_LIBRARIES)
   find_package(Python COMPONENTS Interpreter Development.Module)
else()
   set (PYTHON_FOUND TRUE CACHE BOOL "providing own python lib")
endif()

# OpenSeesPy reliability: functionEvaluator Python, PythonRV 
if(Python_FOUND)
  add_compile_definitions(_PYTHON3)
  include_directories(${Python_INCLUDE_DIRS})
endif()


find_package(MPI)
find_package(MKL)

if(LAPACK_FOUND)
  message(STATUS "LAPACK was found.")
  message(STATUS "LAPACK_LINKER_FLAGS = ${LAPACK_LINKER_FLAGS}")
  message(STATUS "LAPACK_LIBRARIES = ${LAPACK_LIBRARIES}" )
else()
  add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/BLAS")
  add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/LAPACK")
  set(LAPACK_LIBRARIES LAPACK)
endif()

if(PYTHON_FOUND)
  message("Python_FOUND:${Python_FOUND}")
  message("Python_LIBRARIES:${Python_LIBRARIES}")
  message("Python_INCLUDES:${Python_INCLUDE_DIRS}")
else()
  message(STATUS "PYTHON NOT FOUND")
endif()

set(_USE_EXTERNAL_METIS FALSE)
if(DEFINED ENV{EBROOTMETIS} OR (CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/include/metis.h"))
  set(_USE_EXTERNAL_METIS TRUE)
endif()

if(MPI_FOUND)
  message(STATUS "MPI was found.")
  message(STATUS "MPI was found .. path added ${MPI_C_INCLUDE_DIRS} ${MPI_FOUND}")
  if(WIN32)
    set(_mpi_incdirs "")
    foreach(_d ${MPI_C_INCLUDE_DIRS})
      string(REPLACE "Program Files (x86)" "PROGRA~2" _d "${_d}")
      string(REPLACE "Program Files" "PROGRA~1" _d "${_d}")
      list(APPEND _mpi_incdirs "${_d}")
    endforeach()
    include_directories(SYSTEM ${_mpi_incdirs})
    unset(_mpi_incdirs)
    unset(_d)
  else()
    include_directories(SYSTEM ${MPI_C_INCLUDE_DIRS})
  endif()

  if (NOT DEFINED MUMPS_DIR)
     set (MUMPS_FLAG -D_NOMUMPS)
     set (MUMPS_LIBRARIES "")
  else()
     set (MUMPS_FLAG -D_MUMPS)

     if(CMAKE_SYSTEM_NAME STREQUAL "Windows")
       set (MUMPS_LIBRARIES "${MUMPS_DIR}/dmumps.lib;${MUMPS_DIR}/mumps_common.lib;${MUMPS_DIR}/pord.lib")
     elseif(EXISTS "${MUMPS_DIR}/libdmumps.so" AND EXISTS "${MUMPS_DIR}/libmumps_common.so")
       set (MUMPS_LIBRARIES "${MUMPS_DIR}/libdmumps.so;${MUMPS_DIR}/libmumps_common.so")
     elseif(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "${MUMPS_DIR}/libdmumps.dylib" AND EXISTS "${MUMPS_DIR}/libmumps_common.dylib")
       set (MUMPS_LIBRARIES "${MUMPS_DIR}/libdmumps.dylib;${MUMPS_DIR}/libmumps_common.dylib")
     else()
       set (MUMPS_LIBRARIES "${MUMPS_DIR}/libdmumps.a;${MUMPS_DIR}/libmumps_common.a;${MUMPS_DIR}/libpord.a")
     endif()
  endif()

  add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/SuperLU_DIST_4.3/SRC")
  if(NOT _USE_EXTERNAL_METIS)
    add_subdirectory("${PROJECT_SOURCE_DIR}/OTHER/METIS")
  endif()
else()
  message(STATUS "MPI was NOT found.")
endif()

# OpenSeesSP & OpenSeesMP need MPI and a MUMPS install (-DMUMPS_DIR=)
if(MPI_FOUND AND DEFINED MUMPS_DIR)
  set(OPS_BUILD_PARALLEL TRUE)
else()
  set(OPS_BUILD_PARALLEL FALSE)
  message(STATUS "MPI or MUMPS_DIR missing .. OpenSeesSP and OpenSeesMP will not be built")
endif()


if(MKL_FOUND)
  message(STATUS "MKL was found.")
  if (NOT DEFINED SCALAPACK_LIBRARIES)
     set (SCALAPACK_LIBRARIES ${MKL_LIBRARIES})
  endif()
  if(CMAKE_SYSTEM_NAME STREQUAL "Windows")
     if(EXISTS "${MKL_ROOT}/lib/mkl_core.lib")
      set(MKL_LPATH "${MKL_ROOT}/lib")
    elseif(EXISTS "${MKL_ROOT}/lib/intel64/mkl_core.lib")
      set(MKL_LPATH "${MKL_ROOT}/lib/intel64")
    else()
      message(FATAL_ERROR "MKL libraries not found in expected locations")
    endif()

    set (SCALAPACK_LIBRARIES "${MKL_LPATH}/mkl_scalapack_lp64.lib;${MKL_LPATH}/mkl_intel_lp64.lib;${MKL_LPATH}/mkl_sequential.lib;${MKL_LPATH}/mkl_core.lib;${MKL_LPATH}/mkl_blacs_intelmpi_lp64.lib")
  endif()

else()
  message(STATUS "MKL NOT found .. user to provide -DSCALAPACK_LIBRARIES=")

endif()

message(STATUS "SCALAPACK_LIBRARIES=${SCALAPACK_LIBRARIES}")



add_library(OPS_Numerics INTERFACE)

target_link_libraries(OPS_Numerics INTERFACE
       ${ARPACK_LIBRARIES}
       ${CSPARSE_LIBRARIES}
       ${SUPERLU_LIBRARIES}
       ${UMFPACK_LIBRARIES}
       ${TETGEN_LIBRARIES}
       ${TRIANGLE_LIBRARIES}
       ${AMD_LIBRARIES}
       ${ITPACK_LIBRARIES}
       ${LAPACK_LIBRARIES}
       ${EIGENAPI_LIBRARIES}
)

set(TCL_LIBRARIES ${TCL_LIBRARY})


#
# OpenSees OBJECT LIBRARIES
#

add_library(OPS_Matrix             OBJECT)
add_library(OPS_Actor              OBJECT)
add_library(OPS_ObjectBroker       OBJECT)
add_library(OPS_Handler            OBJECT)
add_library(OPS_Recorder           OBJECT)
add_library(OPS_Reliability        OBJECT)
add_library(OPS_Tagged             OBJECT)
add_library(OPS_Utilities          OBJECT)
add_library(OPS_ModelBuilder       OBJECT)
add_library(OPS_Domain             OBJECT)
add_library(OPS_SysOfEqn           OBJECT)
add_library(OPS_SysOfEqnPython     OBJECT)
add_library(OPS_Analysis           OBJECT)
add_library(OPS_ConvergenceTest    OBJECT)
add_library(OPS_Thermal            OBJECT)
add_library(OPS_Element            OBJECT)
add_library(OPS_ElementFortran     OBJECT)
add_library(OPS_Material           OBJECT)
add_library(OPS_MaterialFortran    OBJECT)
add_library(OPS_Damage             OBJECT)
add_library(OPS_Database           OBJECT)
add_library(OPS_INTERPRETER        OBJECT)



#
# Optional Extensions
#

add_library(OPS_Paraview           OBJECT EXCLUDE_FROM_ALL)
add_library(OPS_Renderer           OBJECT EXCLUDE_FROM_ALL)
add_library(OPS_Graphics           OBJECT EXCLUDE_FROM_ALL)
add_library(OPS_Graphics_Default   OBJECT EXCLUDE_FROM_ALL)
add_library(OPS_Graphics_GL        OBJECT EXCLUDE_FROM_ALL)
add_library(OPS_PFEM               OBJECT EXCLUDE_FROM_ALL)

#
# Tcl Interpreter Library & special include and link directives
#

add_library(OPS_InterpTcl          STATIC)

target_compile_definitions(OPS_InterpTcl PUBLIC _TCL85)
if(NOT EXISTS "${CMAKE_BINARY_DIR}/conanbuildinfo.cmake")
  target_include_directories(OPS_InterpTcl PUBLIC ${TCL_INCLUDE_PATH})
  target_link_libraries(OPS_InterpTcl PRIVATE ${TCL_LIBRARIES})
endif()

#
# OpenSees G3 Library - a slimmed down OpenSees
#

add_library(G3)

target_link_libraries(G3
    coordTransformation
    damping
    OPS_Matrix
    OPS_Analysis
    OPS_ModelBuilder
    OPS_Domain
    OPS_ConvergenceTest
    OPS_Element
    OPS_Material
    OPS_Recorder
    OPS_Handler
    OPS_SysOfEqn
    OPS_Tagged
    OPS_Utilities
    graph
    OPS_Actor
    OPS_ObjectBroker
    OPS_Numerics
    OPS_INTERPRETER
)

#
# OpenSees Libray
#

add_library(OpenSeesLIB  EXCLUDE_FROM_ALL)

#
# For UMFPACK long int DLONG version -- Gustavo, Michael
#
target_compile_definitions(OpenSeesLIB PUBLIC _UMFPACK_DLONG)

target_link_libraries(OpenSeesLIB
    ${OPS_Extension_List}
    OPS_Actor
    OPS_Analysis
    OPS_ConvergenceTest
    OPS_Damage
    OPS_Database
    OPS_Domain
    graph
    OPS_Element
    OPS_ElementFortran
    OPS_Handler
    OPS_INTERPRETER
    OPS_Material
    OPS_MaterialFortran
    OPS_Material_YieldSurface
    OPS_Matrix
    OPS_ModelBuilder
    OPS_ObjectBroker
    OPS_PFEM
    OPS_Recorder
    coordTransformation
    damping
    OPS_Renderer
    OPS_Section_Repres
    OPS_Section_YieldSurface
    OPS_SysOfEqn
    OPS_Thermal
    OPS_OS_Specific_libs
    OPS_Tagged
    OPS_Utilities
)


# ########################################################################
#
# EXECUTABLES
#
# ########################################################################

add_executable(OpenSees EXCLUDE_FROM_ALL
  ${OPS_SRC_DIR}/tcl/tclAppInit.cpp
  ${OPS_SRC_DIR}/tcl/tclMain.cpp
  ${OPS_SRC_DIR}/tcl/commands.cpp
  ${OPS_SRC_DIR}/actor/objectBroker/FEM_ObjectBrokerAllClasses.cpp
)

if(TARGET TCL::TCL)
    message(STATUS "Conan TCL found at: ${tcl_PACKAGE_FOLDER}")
    set(CONAN_TCL_LIB_DIR "${tcl_PACKAGE_FOLDER}/lib")
    file(MAKE_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}/lib/tcl8.6)
    add_custom_command(
        TARGET OpenSees POST_BUILD
        COMMENT "Copying init.tcl from Conan TCL to binary directory"
        COMMAND ${CMAKE_COMMAND} -E copy
        "${CONAN_TCL_LIB_DIR}/tcl8.6/init.tcl"
        "${CMAKE_CURRENT_BINARY_DIR}/lib/tcl8.6"
    )
else()
    message(STATUS "Using System TCL")
    target_include_directories(OpenSees PUBLIC ${TCL_INCLUDE_PATH})
    file(COPY ${TCL_INCLUDE_PATH}/../lib/tcl8.6
         DESTINATION ${PROJECT_BINARY_DIR}/lib/tcl8.6
         FILES_MATCHING PATTERN "*.tcl")
endif()


target_link_libraries(OpenSees
  OPS_InterpTcl
  coordTransformation
  OpenSeesLIB
  OPS_Reliability
  OPS_ReliabilityTcl
  OPS_Numerics
  OPS_Recorder
  ${CMAKE_DL_LIBS}
  HDF5::HDF5
  tcl::tcl
  ZLIB::ZLIB
  Eigen3::Eigen
)

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND Python_FOUND)
  set_target_properties(OpenSees PROPERTIES LINK_FLAGS "-undefined dynamic_lookup")
endif()


#
# OpenSeesSP Tcl Parallel Interpreter
#

if(OPS_BUILD_PARALLEL)
if(TARGET OPS_INTERPRETER)
    target_include_directories(OPS_INTERPRETER PRIVATE ${MPI_CXX_INCLUDE_DIRS})
    if(DEFINED OPENMPI)
        target_compile_definitions(OPS_INTERPRETER PRIVATE _PARALLEL_INTERPRETERS ${MUMPS_FLAG} _OPENMPI)
    else()
        target_compile_definitions(OPS_INTERPRETER PRIVATE _PARALLEL_INTERPRETERS ${MUMPS_FLAG})
    endif()
endif()
if(TARGET OpenSeesLIB)
    if(DEFINED OPENMPI)
        target_compile_definitions(OpenSeesLIB PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG} _OPENMPI)
    else()
        target_compile_definitions(OpenSeesLIB PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG})
    endif()
endif()
endif()

if(OPS_BUILD_PARALLEL)

    add_executable(OpenSeesSP EXCLUDE_FROM_ALL
      ${OPS_SRC_DIR}/tcl/mpiMain.cpp
      ${OPS_SRC_DIR}/tcl/tclMain.cpp
      ${OPS_SRC_DIR}/tcl/commands.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomain.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainEleIter.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainSubIter.cpp
      ${OPS_SRC_DIR}/actor/objectBroker/FEM_ObjectBrokerAllClasses.cpp
      ${OPS_SRC_DIR}/actor/machineBroker/MPI_MachineBroker.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/sparseGEN/DistributedSuperLU.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/sparseGEN/DistributedSparseGenColLinSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/sparseGEN/DistributedSparseGenRowLinSOE.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ActorSubdomain.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ShadowSubdomain.cpp
    )

    target_include_directories(OpenSeesSP PRIVATE ${MUMPS_DIR}/_deps/mumps-src/include ${MPI_CXX_INCLUDE_DIRS})
    target_compile_options(OpenSeesSP PRIVATE ${MPI_CXX_COMPILE_FLAGS})

    if (DEFINED OPENMPI)
        target_compile_definitions(OpenSeesSP
        PUBLIC _PARALLEL_PROCESSING ${MUMPS_FLAG} _OPENMPI)
    else()
        target_compile_definitions(OpenSeesSP
        PUBLIC _PARALLEL_PROCESSING ${MUMPS_FLAG})
    endif()

    target_link_libraries(OpenSeesSP
       OPS_InterpTcl
       OpenSeesLIB
       OPS_Reliability
       OPS_ReliabilityTcl
       OPS_Recorder
       SUPERLU_DIST
       OPS_Numerics
       ${MUMPS_LIBRARIES}
       ${CMAKE_DL_LIBS}
       HDF5::HDF5
       tcl::tcl
       ZLIB::ZLIB
       Eigen3::Eigen
       ${MPI_CXX_LIBRARIES}
       ${SCALAPACK_LIBRARIES}
       ${MPI_Fortran_LIBRARIES}
       ${MPI_CXX_LINK_FLAGS}
    )
    if(NOT _USE_EXTERNAL_METIS)
        target_link_libraries(OpenSeesSP METIS)
    elseif(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/lib/libmetis.dylib")
        target_link_libraries(OpenSeesSP "/opt/local/lib/libmetis.dylib")
    endif()

endif()


#
# OpenSeesMP Tcl MPI Interpreter
#

if(OPS_BUILD_PARALLEL)

    add_executable(OpenSeesMP EXCLUDE_FROM_ALL
      ${OPS_SRC_DIR}/tcl/mpiParameterMain.cpp
      ${OPS_SRC_DIR}/tcl/tclMain.cpp
      ${OPS_SRC_DIR}/tcl/commands.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomain.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainEleIter.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainSubIter.cpp
      ${OPS_SRC_DIR}/actor/machineBroker/MPI_MachineBroker.cpp
      ${OPS_SRC_DIR}/actor/objectBroker/FEM_ObjectBrokerAllClasses.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSolver.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ActorSubdomain.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ShadowSubdomain.cpp
    )

    target_include_directories(OpenSeesMP PRIVATE ${MUMPS_DIR}/_deps/mumps-src/include ${MPI_CXX_INCLUDE_DIRS})
    target_compile_options(OpenSeesMP PRIVATE ${MPI_CXX_COMPILE_FLAGS})

    if (DEFINED OPENMPI)
        target_compile_definitions(OpenSeesMP
        PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG} _OPENMPI)
    else()
        target_compile_definitions(OpenSeesMP
        PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG})
    endif()

    target_link_libraries(OpenSeesMP
       OPS_InterpTcl
       OpenSeesLIB
       OPS_Reliability
       OPS_ReliabilityTcl
       OPS_Recorder
       SUPERLU_DIST
       OPS_Numerics
       ${MUMPS_LIBRARIES}
       ${CMAKE_DL_LIBS}
       HDF5::HDF5
       tcl::tcl	
       ZLIB::ZLIB		
       Eigen3::Eigen
       ${MPI_CXX_LIBRARIES}
       ${SCALAPACK_LIBRARIES}
       ${MPI_Fortran_LIBRARIES}
       ${MPI_CXX_LINK_FLAGS}
    )
    if(NOT _USE_EXTERNAL_METIS)
        target_link_libraries(OpenSeesMP METIS)
    elseif(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/lib/libmetis.dylib")
        target_link_libraries(OpenSeesMP "/opt/local/lib/libmetis.dylib")
    endif()

endif()


#
# OpenSeesPy Module
#

set(OPENSEESPY_SOURCES
    ${OPS_SRC_DIR}/interpreter/PythonModule.cpp
    ${OPS_SRC_DIR}/actor/objectBroker/FEM_ObjectBrokerAllClasses.cpp
)

if(OPS_BUILD_PARALLEL)
    list(APPEND OPENSEESPY_SOURCES
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomain.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainEleIter.cpp
      ${OPS_SRC_DIR}/domain/domain/partitioned/PartitionedDomainSubIter.cpp
      ${OPS_SRC_DIR}/actor/machineBroker/MPI_MachineBroker.cpp
      ${OPS_SRC_DIR}/actor/channel/MPI_Channel.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/diagonal/MPIDiagonalSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsSolver.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSOE.cpp
      ${OPS_SRC_DIR}/system_of_eqn/linearSOE/mumps/MumpsParallelSolver.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ActorSubdomain.cpp
      ${OPS_SRC_DIR}/domain/subdomain/ShadowSubdomain.cpp
    )
endif()

add_library(OpenSeesPy SHARED EXCLUDE_FROM_ALL
    ${OPENSEESPY_SOURCES}
)

set_target_properties(OpenSeesPy PROPERTIES PREFIX "")

target_include_directories(OpenSeesPy PUBLIC ${Python_INCLUDE_DIRS})

if(OPS_BUILD_PARALLEL)
    get_filename_component(_mumps_root "${MUMPS_DIR}" DIRECTORY)
    target_include_directories(OpenSeesPy PRIVATE
        "${_mumps_root}/include"
        ${MPI_CXX_INCLUDE_DIRS}
    )
    if(DEFINED ENV{EBROOTPARMETIS})
        target_include_directories(OpenSeesPy PRIVATE "$ENV{EBROOTPARMETIS}/include")
    endif()
    if(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/include")
        target_include_directories(OpenSeesPy PRIVATE "/opt/local/include")
    endif()
    target_compile_options(OpenSeesPy PRIVATE ${MPI_CXX_COMPILE_FLAGS})
    if(DEFINED OPENMPI)
        target_compile_definitions(OpenSeesPy PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG} _OPENMPI)
    else()
        target_compile_definitions(OpenSeesPy PUBLIC _PARALLEL_INTERPRETERS ${MUMPS_FLAG})
    endif()
endif()

target_link_libraries(OpenSeesPy
   OpenSeesLIB
   OPS_SysOfEqnPython   
   OPS_Reliability
   OPS_Recorder
   OPS_Numerics
   HDF5::HDF5
   ZLIB::ZLIB
   Eigen3::Eigen
)

# if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
#   target_link_options(OpenSeesPy PRIVATE -Wl,-undefined,dynamic_lookup)
#   foreach(_tgt OpenSeesPy OPS_INTERPRETER OPS_SysOfEqnPython)
#     if(TARGET ${_tgt})
#       get_target_property(_libs ${_tgt} LINK_LIBRARIES)
#       if(_libs)
#         list(FILTER _libs EXCLUDE REGEX "Python\\.framework|^-framework$|^Python$")
#         set_target_properties(${_tgt} PROPERTIES LINK_LIBRARIES "${_libs}")
#       endif()
#     endif()
#   endforeach()
# endif()

if(OPS_BUILD_PARALLEL)
    if(NOT _USE_EXTERNAL_METIS)
        target_link_libraries(OpenSeesPy METIS)
    endif()
    target_link_libraries(OpenSeesPy
       SUPERLU_DIST
       ${MUMPS_LIBRARIES}
       ${SCALAPACK_LIBRARIES}
       ${MPI_CXX_LIBRARIES}
       ${MPI_Fortran_LIBRARIES}
       ${MPI_CXX_LINK_FLAGS}
    )
    if(DEFINED ENV{EBROOTPARMETIS})
        if(EXISTS "$ENV{EBROOTPARMETIS}/lib/libparmetis.so")
            target_link_libraries(OpenSeesPy "$ENV{EBROOTPARMETIS}/lib/libparmetis.so")
        endif()
    endif()
    if(DEFINED ENV{EBROOTMETIS})
        if(EXISTS "$ENV{EBROOTMETIS}/lib/libmetis.so")
            target_link_libraries(OpenSeesPy "$ENV{EBROOTMETIS}/lib/libmetis.so")
        elseif(EXISTS "$ENV{EBROOTMETIS}/lib/libmetis.a")
            target_link_libraries(OpenSeesPy "$ENV{EBROOTMETIS}/lib/libmetis.a")
        endif()
    endif()
    if(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/lib/libmetis.dylib")
        target_link_libraries(OpenSeesPy "/opt/local/lib/libmetis.dylib")
    endif()
    if(DEFINED ENV{EBROOTSCOTCH})
        target_link_libraries(OpenSeesPy
            -Wl,--start-group
            "$ENV{EBROOTSCOTCH}/lib/libptesmumps.a"
            "$ENV{EBROOTSCOTCH}/lib/libesmumps.a"
            "$ENV{EBROOTSCOTCH}/lib/libptscotch.a"
            "$ENV{EBROOTSCOTCH}/lib/libscotch.a"
            "$ENV{EBROOTSCOTCH}/lib/libptscotcherr.a"
            "$ENV{EBROOTSCOTCH}/lib/libscotcherr.a"
            "$ENV{EBROOTSCOTCH}/lib/libptscotcherrexit.a"
            "$ENV{EBROOTSCOTCH}/lib/libscotcherrexit.a"
            -Wl,--end-group
        )
    endif()
endif()


#
# INSTALL
#

install (TARGETS OpenSees DESTINATION bin)
if (TCL_INIT_FILE)
   install(FILES "${TCL_INIT_FILE}"
       DESTINATION library
   )
endif()

if (WIN32)
  set(OPS_PYTHON_MODULE_NAME opensees.pyd)
else()
  set(OPS_PYTHON_MODULE_NAME opensees.so)
endif()
install(PROGRAMS $<TARGET_FILE:OpenSeesPy>
        DESTINATION bin
        RENAME ${OPS_PYTHON_MODULE_NAME})

if (OPS_BUILD_PARALLEL)
    install(TARGETS OpenSeesSP DESTINATION bin OPTIONAL)
    install(TARGETS OpenSeesMP DESTINATION bin OPTIONAL)
endif()


set_target_properties(${OPS_FINAL_TARGET} PROPERTIES EXCLUDE_FROM_ALL OFF)

add_subdirectory(${OPS_SRC_DIR})

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  message(STATUS "[OPS-MACOS] Applying Darwin Python link-cleanup and dynamic_lookup")

  if(TARGET OpenSeesPy)
    target_link_options(OpenSeesPy PRIVATE -Wl,-undefined,dynamic_lookup)
    message(STATUS "[OPS-MACOS] Added -Wl,-undefined,dynamic_lookup to OpenSeesPy")
  endif()

  get_property(_all_targets DIRECTORY "${CMAKE_SOURCE_DIR}" PROPERTY BUILDSYSTEM_TARGETS)
  foreach(_tgt IN LISTS _all_targets)
    if(TARGET ${_tgt})
      get_target_property(_imp ${_tgt} IMPORTED)
      if(_imp AND _tgt MATCHES "^(Python|Python3)::")
        set_target_properties(${_tgt} PROPERTIES
          IMPORTED_LOCATION ""
          IMPORTED_LOCATION_RELEASE ""
          IMPORTED_LOCATION_DEBUG ""
          IMPORTED_LOCATION_MINSIZEREL ""
          IMPORTED_LOCATION_RELWITHDEBINFO ""
          INTERFACE_LINK_LIBRARIES ""
        )
        message(STATUS "[OPS-MACOS] Cleared IMPORTED_LOCATION and INTERFACE_LINK_LIBRARIES on imported target ${_tgt}")
      endif()

      foreach(_prop LINK_LIBRARIES INTERFACE_LINK_LIBRARIES)
        get_target_property(_libs ${_tgt} ${_prop})
        if(_libs)
          set(_before_libs "${_libs}")
          list(FILTER _libs EXCLUDE REGEX "Python\\.framework|libpython3\\.14|^-framework$|^Python$|(Python3?|Python)::|\\$<.*Python.*>")
          if(NOT "${_libs}" STREQUAL "${_before_libs}")
            set_target_properties(${_tgt} PROPERTIES ${_prop} "${_libs}")
            message(STATUS "[OPS-MACOS] Filtered ${_tgt} ${_prop}: removed Python entries")
          endif()
        endif()
      endforeach()
    endif()
  endforeach()
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  message(STATUS "[PRE-BUILD] Python_FOUND=${Python_FOUND} Python_INCLUDE_DIRS=${Python_INCLUDE_DIRS}")
  message(STATUS "[PRE-BUILD] MUMPS_DIR=${MUMPS_DIR} MUMPS_LIBRARIES=${MUMPS_LIBRARIES}")
  message(STATUS "[PRE-BUILD] _USE_EXTERNAL_METIS=${_USE_EXTERNAL_METIS}")
  if(TARGET OpenSeesPy)
    get_target_property(_py_libs OpenSeesPy LINK_LIBRARIES)
    message(STATUS "[PRE-BUILD] OpenSeesPy LINK_LIBRARIES=${_py_libs}")
  endif()
  if(TARGET OPS_SysOfEqnPython)
    get_target_property(_spy_libs OPS_SysOfEqnPython LINK_LIBRARIES)
    message(STATUS "[PRE-BUILD] OPS_SysOfEqnPython LINK_LIBRARIES=${_spy_libs}")
  endif()
endif()

if(CMAKE_SYSTEM_NAME STREQUAL "Darwin")
  foreach(_tgt OpenSeesPy OPS_SysOfEqnPython Python3::Python Python::Module)
    if(TARGET ${_tgt})
      foreach(_prop LINK_LIBRARIES INTERFACE_LINK_LIBRARIES LINK_OPTIONS INTERFACE_LINK_OPTIONS IMPORTED_LOCATION IMPORTED_LOCATION_RELEASE IMPORTED_LIBNAME)
        get_target_property(_val ${_tgt} ${_prop})
        if(_val)
          message(STATUS "[DEBUG-PY] ${_tgt} ${_prop} = ${_val}")
        endif()
      endforeach()
    endif()
  endforeach()
endif()

if(OPS_BUILD_PARALLEL)
    if(DEFINED ENV{EBROOTMETIS} AND TARGET OPS_INTERPRETER)
        target_include_directories(OPS_INTERPRETER BEFORE PRIVATE "$ENV{EBROOTMETIS}/include")
    endif()
    if(DEFINED ENV{EBROOTMUMPS})
        if(TARGET OPS_INTERPRETER)
            target_include_directories(OPS_INTERPRETER BEFORE PRIVATE "$ENV{EBROOTMUMPS}/include")
        endif()
        if(TARGET OPS_SysOfEqn)
            target_include_directories(OPS_SysOfEqn BEFORE PRIVATE "$ENV{EBROOTMUMPS}/include")
        endif()
        if(TARGET OpenSeesPy)
            target_include_directories(OpenSeesPy BEFORE PRIVATE "$ENV{EBROOTMUMPS}/include")
        endif()
    endif()
    if(CMAKE_SYSTEM_NAME STREQUAL "Darwin" AND EXISTS "/opt/local/include")
        foreach(_tgt IN ITEMS OPS_INTERPRETER OPS_SysOfEqn OpenSeesPy)
            if(TARGET ${_tgt})
                target_include_directories(${_tgt} BEFORE PRIVATE "/opt/local/include")
            endif()
        endforeach()
    endif()
endif()

include(CTest)
if(BUILD_TESTING)
  add_subdirectory(${PROJECT_SOURCE_DIR}/tests)
endif()




#==============================================================================
#                            Configure targets
#
#==============================================================================




#==============================================================================
#                            Apply Options
#
#==============================================================================
if(FMK)
    add_compile_definitions(
        _HAVE_Damage2p
        _HAVE_PSUMAT
        _HAVE_PML
        _FILIP_LHNMYS
    )
endif()

message("OPS >>> Configuring OpenSees extensions")
foreach(extension IN LISTS OPS_SysOfEqn_List OPS_Element_List OPS_Extension_List)
    string(TOUPPER "${extension}" ext_flag)
    string(REGEX REPLACE "^OPS_" "OPSDEF_" ext_flag "${ext_flag}")
    add_compile_definitions(${ext_flag})
endforeach()
foreach(extension IN LISTS OPS_Exclude_List)
    string(TOUPPER "${extension}" ext_flag)
    string(REGEX REPLACE "^OPS_" "OPS_EXCLUDE_" ext_flag "${ext_flag}")
    message("    Adding macro definition '${ext_flag}'")
    add_compile_definitions(${ext_flag})
endforeach()


if (${OPS_Use_Graphics_Option} STREQUAL "Base")
  target_link_libraries(${OPS_FINAL_TARGET} OPS_Graphics_Default OPS_Graphics)

elseif (${OPS_Use_Graphics_Option} STREQUAL "OpenGL")
  message("OPS >>> Including OpenGL graphics option")
  set_source_files_properties(
      "${OPS_SRC_DIR}/recorder/AlgorithmIncrements.cpp"
      "${OPS_SRC_DIR}/recorder/FilePlotter.cpp"
      "${OPS_SRC_DIR}/renderer/main.cpp"
      "${OPS_SRC_DIR}/renderer/OpenGlDevice.cpp"
      "${OPS_SRC_DIR}/renderer/OpenGlRenderer.cpp"
      "${OPS_SRC_DIR}/tcl/TclFeViewer.cpp"
      "${OPS_SRC_DIR}/tcl/TclVideoPlayer.cpp"

    PROPERTIES COMPILE_DEFINITIONS _AGL
  )
  target_link_libraries(${OPS_FINAL_TARGET} OPS_Graphics_GL OPS_Graphics)
else()
  add_compile_definitions(_NOGRAPHICS)
endif()


add_compile_definitions(_RELIABILITY)


if(HDF5_FOUND)
   include_directories(${HDF5_INCLUDE_DIR})
   set(_hdf5_libs hdf5 hdf5_cpp)
   if (HDF5_VERSION VERSION_GREATER_EQUAL 1.12.0)
         add_compile_definitions(_H5DRM)
         add_compile_definitions(_HDF5)
         message(STATUS "OPS >>> Have HDF5 and VERSION >= 1.12.0")
   endif()
else()
   message(STATUS "OPS >>> Could not find HDF5")
endif()

if(Eigen3_FOUND)
   include_directories(${Eigen3_INCLUDE_DIR})
   add_compile_definitions(_EIGEN3)
else()
   message(STATUS "OPS >>> Could not find Eigen3")
endif()

if (OPS_Use_Dev_Directories)
  add_subdirectory("${PROJECT_SOURCE_DIR}/DEVELOPER/")
endif()