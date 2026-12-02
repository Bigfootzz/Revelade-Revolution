# luapp — standalone luvit runner (restored from Revelade history, 169fced^:src/luapp/).
# Its only use in this build is the cfgcheck custom target in src/CMakeLists.txt,
# which runs `luapp -v cfgfix --check-only`. The original CMakeLists used the
# long-gone TIG build helpers (tig_add_definitions_for / tig_install /
# TIG_LUAPP_BINARY); this file is a minimal modern replacement that builds the
# same 73-line luapp.cpp against the restored luvit library.
#
# NOTE: cfgfix.lua itself requires a `cubescript` module that does not exist
# anywhere in the tree, so `make cfgcheck` cannot run end to end regardless.
# The luapp binary existing is what the build system needs.

set(LUAPP_BINARY_NAME luapp CACHE INTERNAL "Luapp binary name")

add_definitions(-DCLIENT)

include_directories(${LUVIT_INCLUDE_DIRS})

add_executable(${LUAPP_BINARY_NAME} ${CMAKE_CURRENT_SOURCE_DIR}/luapp.cpp)
target_link_libraries(${LUAPP_BINARY_NAME}
    ${EXTRA_LIBS}
    ${UV_LIBRARIES}
    ${LUVIT_LIBRARIES}
    ${LUAJIT_LIBRARIES}
)
