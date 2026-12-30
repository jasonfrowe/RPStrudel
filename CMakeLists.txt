cmake_minimum_required(VERSION 3.28)

include(${CMAKE_CURRENT_LIST_DIR}/tools/rp6502.cmake)

project(RPStrudel C ASM)

find_package(Python3 REQUIRED COMPONENTS Interpreter)

add_executable(RPStrudel)
rp6502_align(RPStrudel "XRAM_.*")

# OPL2 patches and sound names, loaded into XRAM.
set(PATCHES_BIN ${CMAKE_CURRENT_BINARY_DIR}/patches.bin)
add_custom_command(
    OUTPUT ${PATCHES_BIN}
    COMMAND ${Python3_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/tools/patches.py ${PATCHES_BIN}
    DEPENDS tools/patches.py
    VERBATIM
)
rp6502_asset(RPStrudel XRAM(XRAM_PATCHES) ${PATCHES_BIN})
rp6502_asset(RPStrudel help src/help.txt)

# The parser and the queries are overlays (src/overlay.h): linked to share
# one region of RAM by src/rpstrudel.ld, then copied out of the ELF into ROM
# files that the program reads in when it needs them.
target_link_options(RPStrudel PRIVATE -T ${CMAKE_CURRENT_SOURCE_DIR}/src/rpstrudel.ld)
set_property(TARGET RPStrudel APPEND PROPERTY LINK_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/src/rpstrudel.ld)
get_filename_component(MOS_BIN "${CMAKE_C_COMPILER}" DIRECTORY)
find_program(LLVM_OBJCOPY llvm-objcopy HINTS "${MOS_BIN}" REQUIRED)
foreach(ovl parse query)
    set(out ${CMAKE_CURRENT_BINARY_DIR}/${ovl}.ovl)
    add_custom_command(TARGET RPStrudel POST_BUILD
        COMMAND "${LLVM_OBJCOPY}" -O binary --only-section=.ovl_${ovl} $<TARGET_FILE:RPStrudel>.elf ${out}
        BYPRODUCTS ${out}
        VERBATIM
    )
    rp6502_byproduct(RPStrudel ${ovl}.ovl ${out})
endforeach()

rp6502_executable(RPStrudel DATA default RESET default)
rp6502_web(RPStrudel CONFIG [[
    title: 'RPStrudel',
]])

target_include_directories(RPStrudel PRIVATE src)
# -Oz: RAM is the limit (the pattern engine is ~45K of code), and it saves
# ~17K over -Os. Also at link time: with LTO that is where the code is
# generated, and CMake's Release flags would otherwise make it -O3.
target_compile_options(RPStrudel PRIVATE -Oz -Wall)
target_link_options(RPStrudel PRIVATE -Oz)

target_sources(RPStrudel PRIVATE
    src/main.c
    src/clock.c
    src/opl.c
    src/screen.c
    src/patches.c
    src/rat.c
    src/pool.c
    src/pattern.c
    src/query.c
    src/period.c
    src/sounds.c
    src/scales.c
    src/overlay.c
    src/mini.c
    src/prog.c
    src/player.c
    src/editbuf.c
    src/editor.c
    src/files.c
)
