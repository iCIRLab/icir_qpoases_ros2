cmake_minimum_required(VERSION 3.8)
project(icir_qpoases)

SET(PROJECT_DESCRIPTION "qpOASES for icir Lab in CNU")
SET(PROJECT_URL "https://github.com/iCIRLab/icir_qpOASES")

SET(CXX_DISABLE_WERROR TRUE)
SET(CMAKE_VERBOSE_MAKEFILE TRUE)
add_compile_options(-std=c++17 -O3 -DNDEBUG)

INCLUDE(cmake/boost.cmake)
INCLUDE(cmake/python.cmake)
INCLUDE(cmake/ide.cmake)
INCLUDE(cmake/apple.cmake)

find_package(ament_cmake REQUIRED)

add_definitions(-D__NO_COPYRIGHT__ -D__SUPPRESSANYOUTPUT__)

FILE(GLOB ${PROJECT_NAME}_HEADERS
  include/*.hpp
  include/qpOASES/*.hpp
  include/qpOASES/*.ipp
  include/qpOASES/extras/*.hpp
  include/qpOASES/extras/*.ipp
  )

FILE(GLOB ${PROJECT_NAME}_SRCS src/*.cpp src/extras/*.cpp)

ADD_HEADER_GROUP(${PROJECT_NAME}_HEADERS)
ADD_SOURCE_GROUP(${PROJECT_NAME}_SRCS)

ADD_LIBRARY(${PROJECT_NAME} SHARED ${${PROJECT_NAME}_SRCS} ${${PROJECT_NAME}_HEADERS})
TARGET_INCLUDE_DIRECTORIES(${PROJECT_NAME} PUBLIC
  $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
  $<INSTALL_INTERFACE:include>)

install(
  DIRECTORY include/
  DESTINATION include
)

install(
  TARGETS ${PROJECT_NAME}
  EXPORT export_${PROJECT_NAME}
  ARCHIVE DESTINATION lib
  LIBRARY DESTINATION lib
  RUNTIME DESTINATION bin
)

ament_export_targets(export_${PROJECT_NAME} HAS_LIBRARY_TARGET)
ament_export_include_directories(include)
ament_export_libraries(${PROJECT_NAME})

ament_package()
