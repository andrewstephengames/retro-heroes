# Retro Heroes

## Introduction
Retro Heroes is a turn-based 2-player RPG game written in C++.

<p align="center">
    <img src="doc/menu.png" width="640" height="360" />
</p>

## Objective
The objective of the game is to defeat the other hero by using one's own abilities.

## Features

The game has two modes:

* PvP - you can fight with a player (they use a different set of keys)

* PvE - you can fight with a bot (entity)

Each player starts off with `100 HP`, a random color to distinguish him from the other player and **three** abilities to choose from:

* `Attack` - the player deals 10 damage to the opponent, but cannot deal any more damage after the opponent reaches 0 HP.

* `Heal` - the player heals 10 hit points, but cannot heal over the limit of 100 HP

* `Special Attack` - the player deals 20 damage to the opponent, but cannot deal any more damage after the opponent reaches 0 HP.

Each turn, one player can pick only one ability.

The player wins when the other player reaches 0 HP.

<p align="center">
    <img src="doc/gameplay.png" width="640" height="360" />
</p>

## How do I play?

You can play the game on <a href="https://andreistefanescu.com/retro-heroes">my website</a> or you may self-host the game locally using a simple HTTP server such as `python -m http.server` or `XAMMP`.

The game can also be run on native platforms, such as `Windows` and `Linux`, by using the <a href="src/co">compilation script</a> provided.

## How do I compile for native?

* Windows: WSL is required (get it <a href="https://learn.microsoft.com/en-us/windows/wsl/">here</a>)

```
sudo apt install g++-mingw-w64-x86-64 gcc-mingw-w64-base git
```

```
git clone https://github.com/andrewstephengames/retro-heroes
```

```
cd retro-heroes
```

```
mkdir build
```

```
cd src
```

```
./co
```

* Linux: similar method, distro package names may differ

```
sudo apt install g++ git
```

```
git clone https://github.com/andrewstephengames/retro-heroes
```

```
cd retro-heroes
```

```
mkdir build
```

```
cd src
```

```
./co
```
* Web: emsdk is needed (official guide <a href="https://emscripten.org/docs/getting_started/downloads.html">here</a>, same install procedure on both Windows (WSL) and Linux
```
sudo apt install git
```

```
git clone https://github.com/emscripten-core/emsdk.git
```

```
cd emsdk
```

```
./emsdk install latest
```

```
./emsdk activate latest
```

```
source ./emsdk_env.sh
```

```
git clone https://github.com/andrewstephengames/retro-heroes
```

```
cd retro-heroes
```

```
mkdir build
```

```
cd src
```

```
./co
```

The resulting game binaries are in the `build` folder.
