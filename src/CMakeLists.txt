Python_add_library(${BUILD_TARGET}
  action.h
  bitboard.h
  bitboard.cpp
  env.h
  player.h
  pybind11.cpp
)

target_link_libraries(${BUILD_TARGET} PRIVATE
  pybind11::headers
)

if (OPENMP_FOUND)
  target_link_libraries(${BUILD_TARGET} PRIVATE OpenMP::OpenMP_CXX)
endif()

set_target_properties(${BUILD_TARGET} PROPERTIES
  INTERPROCEDURAL_OPTIMIZATION ON
  CXX_VISIBILITY_PRESET "hidden"
)

target_compile_definitions(${BUILD_TARGET} PRIVATE VERSION_INFO=${PROJECT_VERSION})

pybind11_extension(${BUILD_TARGET})
pybind11_strip(${BUILD_TARGET})
