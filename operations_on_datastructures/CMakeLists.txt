# This file configures the build process for data structure operations.
# It automatically finds all C++ source files in this directory
# and creates a separate executable for each file.
# Developers and students can use it to build and run individual
# programs using CMake without compiling each file manually.
# The executables are installed in bin/operations_on_datastructures.# If necessary, use the RELATIVE flag, otherwise each source file may be listed
# with full pathname. RELATIVE may makes it easier to extract an executable name
# automatically.
file( GLOB APP_SOURCES RELATIVE ${CMAKE_CURRENT_SOURCE_DIR} *.cpp )
# file( GLOB APP_SOURCES ${CMAKE_SOURCE_DIR}/*.c )
# AUX_SOURCE_DIRECTORY(${CMAKE_CURRENT_SOURCE_DIR} APP_SOURCES)
foreach( testsourcefile ${APP_SOURCES} )
    # I used a simple string replace, to cut off .cpp.
    string( REPLACE ".cpp" "" testname ${testsourcefile} )
    add_executable( ${testname} ${testsourcefile} )

    set_target_properties(${testname} PROPERTIES LINKER_LANGUAGE CXX)
    install(TARGETS ${testname} DESTINATION "bin/operations_on_datastructures")

endforeach( testsourcefile ${APP_SOURCES} )
