cmake_minimum_required(VERSION 3.12)
project(ms213x_flash C)

set(CMAKE_C_STANDARD 99)
add_compile_options(-Wall -Os)

find_package(PkgConfig REQUIRED)

if (WIN32)
    set(PKG_CONFIG_USE_STATIC_LIBS ON)
    pkg_check_modules(HIDAPI REQUIRED hidapi)
	set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -static")
elseif (UNIX)
    set(PKG_CONFIG_USE_STATIC_LIBS OFF)

    pkg_check_modules(HIDAPI QUIET hidapi-hidraw)
    if (NOT HIDAPI_FOUND)
        pkg_check_modules(HIDAPI REQUIRED hidapi)
    endif()
endif()

pkg_check_modules(LIBUSB REQUIRED libusb-1.0)

add_executable(ms213x_flash ms213x_flash.c)

target_include_directories(ms213x_flash PRIVATE
    ${LIBUSB_INCLUDE_DIRS}
    ${HIDAPI_INCLUDE_DIRS}
)

target_compile_options(ms213x_flash PRIVATE
    ${LIBUSB_CFLAGS_OTHER}
    ${HIDAPI_CFLAGS_OTHER}
)

target_link_directories(ms213x_flash PRIVATE
    ${LIBUSB_LIBRARY_DIRS}
    ${HIDAPI_LIBRARY_DIRS}
)

target_link_libraries(ms213x_flash
    ${LIBUSB_LIBRARIES}
    ${HIDAPI_LIBRARIES}
)

if (WIN32)
    add_custom_command(TARGET ms213x_flash POST_BUILD
        COMMAND strip --strip-all $<TARGET_FILE:ms213x_flash>
        COMMENT "Stripping executable"
    )
endif()
