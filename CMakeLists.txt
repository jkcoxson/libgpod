set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
cmake_minimum_required(VERSION 3.15)
project(gpod C)

# --- Define preprocessor constants ---
add_definitions(-DGETTEXT_PACKAGE=\"gpod\")
add_definitions(-DLIBGPOD_BLOB_DIR=\"buildroot\")

# --- Find required packages ---
find_package(PkgConfig REQUIRED)

pkg_check_modules(GLIB REQUIRED glib-2.0 gobject-2.0 gmodule-2.0)

find_package(ZLIB REQUIRED)
find_package(SQLite3 REQUIRED)

# --- Source Files and Library Definition ---
file(GLOB SOURCES src/*.c)
file(GLOB HEADERS src/*.h)

add_library(gpod STATIC ${SOURCES})

# --- Include Directories ---
target_include_directories(gpod
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/src
    PRIVATE
        ${GLIB_INCLUDE_DIRS}
        ${PLIST_INCLUDE_DIRS}
        ${ZLIB_INCLUDE_DIRS}
        ${SQLite3_INCLUDE_DIRS}
)

# --- Link Libraries ---
target_link_directories(gpod PRIVATE ${GLIB_LIBRARY_DIRS})
target_link_directories(gpod PRIVATE /opt/homebrew/opt/glib/lib)
target_link_directories(gpod PRIVATE /usr/local/lib)
target_link_libraries(gpod
    PUBLIC
        ${GLIB_LIBRARIES}
        ${PLIST_LIBRARIES}
        ZLIB::ZLIB
        plist-2.0
        sqlite3
        # SQLite3::SQLite3
)

# --- Compile Options ---
target_compile_options(gpod PRIVATE ${GLIB_CFLAGS_OTHER})

# --- Installation ---
install(TARGETS gpod LIBRARY DESTINATION lib)
install(FILES ${HEADERS} DESTINATION include/gpod)

add_executable(pls ${CMAKE_CURRENT_SOURCE_DIR}/tests/itdb_main.c)

target_include_directories(pls
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}/src
    PRIVATE
        ${GLIB_INCLUDE_DIRS}
        ${PLIST_INCLUDE_DIRS}
        ${ZLIB_INCLUDE_DIRS}
        ${SQLite3_INCLUDE_DIRS}
)
target_link_directories(pls PRIVATE ${GLIB_LIBRARY_DIRS})
target_link_libraries(pls gpod ${GLIB_LIBRARIES} ${GOBJECT_LIBRARIES} ${GMODULE_LIBRARIES} ${INTL_LIBRARIES})
