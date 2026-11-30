# Async Love Floresta
Async Love Floresta is an program that let you debug the player in the game [love floresta](https://github.com/limidadidou/files/wiki/Love-Floresta)
# How to use
To use async love floresta, first, install it, and after, type async /add to add the Async Love Floresta to love floresta

And to remove, type async /delete
# WARNING!!!
The async love floresta overwrite and delete all of your love floresta mods, to add it with the other mods, depending for your mod, adapt this code:
```lua
local Mod = {}
local jogov=nil
function Mod.init(jogo)
    jogov=jogo
end
function Mod.keypressed(key)
    if key=="l" then
        print("----XDebug debug----")
        print("Player speed:", jogov.player.speed)
        print("Player angle:", jogov.player.r)
        print("Player x:", jogov.player.x)
        print("Player y:", jogov.player.y)
        print("Player angle:", jogov.player.angle)
        print("Player radius:", jogov.player.r)
        print("--------------------")
    end
    if key=="k" then
        for k, v in pairs(jogov.player) do
            print(k, "=", v)
        end
    end
end
return Mod
```