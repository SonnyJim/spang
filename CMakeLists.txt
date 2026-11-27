cmake_minimum_required(VERSION 3.16)
project(spang C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS ON)

find_package(PkgConfig REQUIRED)
pkg_check_modules(SDL2 REQUIRED IMPORTED_TARGET sdl2)
pkg_check_modules(SDL2_IMAGE REQUIRED IMPORTED_TARGET SDL2_image)
pkg_check_modules(SDL2_MIXER REQUIRED IMPORTED_TARGET SDL2_mixer)
pkg_check_modules(SDL2_TTF REQUIRED IMPORTED_TARGET SDL2_ttf)
pkg_check_modules(SDL2_NET REQUIRED IMPORTED_TARGET SDL2_net)

add_executable(spang
    spang.c
    balls.c
    combo.c
    overlay.c
    player.c
    powerup.c
    sdl.c
    bullets.c
    explosion.c
    enemy.c
    detect.c
    levels.c
    level.c
    resources.c
    hiscore.c
    bg.c
    hsentry.c
    game.c
    amode.c
    bonus.c
    config.c
    input.c
    record.c
    random.c
    network.c
    playback.c
    zlib.c
    demo.c
)
target_link_libraries(spang PRIVATE
    PkgConfig::SDL2
    PkgConfig::SDL2_IMAGE
    PkgConfig::SDL2_MIXER
    PkgConfig::SDL2_TTF
    PkgConfig::SDL2_NET
    m
    z
)

add_executable(spang_srv
    server/spang_srv.c
    server/scores.c
)
target_link_libraries(spang_srv PRIVATE
    PkgConfig::SDL2
    PkgConfig::SDL2_NET
)
