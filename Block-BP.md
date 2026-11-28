# Explanation
Is an minecraft bedrock behavour pack that let you administrate an server!!!

To administrate, give you a feather and rename it `browser`
# Code
The code of the behavour pack is in javascript and is:

```javascript
import { world } from "@minecraft/server"
import { ActionFormData, MessageFormData, ModalFormData } from "@minecraft/server-ui"
world.afterEvents.itemUse.subscribe((event) => {
    const player = event.source
    const item = event.itemStack
    if (item.typeId === "minecraft:feather") {
        if (item.nameTag === "browser") {
            const form = new ActionFormData()
                .title("Menu de Comandos")
                .button("Tremer tela")
                .button("Blockear outro jogador")
                .button("Desblockear outro jogador")
                .button("Adicionar invisibilidade")
                .button("Remover invisibilidade")
                .button("Dizer entidade que tu olhas")
                .button("Iniciar Emergencia")
                .button("Desativar output")
                .button("Ativar output")
                .button("Dar um item")
                .button("Matar do olhar")
                .button("Fatal kill do olhar")
                .button("Efeitos")
                .button("Porque nunca aceitou tchat")
                .button("Porque nunca teve acentos")
            form.show(player).then((response) => {
                if (response.selection === 0) {
                    player.runCommand("camerashake add @s 1 1")
                } else if (response.selection === 1) {
                    const headlocation = player.getHeadLocation()
                    const viewdir = player.getViewDirection()
                    const raycast = player.dimension.getEntitiesFromRay(headlocation, viewdir, {
                        maxDistance: 10
                    })
                    if (raycast.length > 1) {
                        if (raycast[1].entity.typeId === "minecraft:player") {
                            player.runCommand(`inputpermission ${raycast[1].entity.nameTag} movement disabled`)
                        }
                    }
                } else if (response.selection === 2) {
                    const headlocation = player.getHeadLocation()
                    const viewdir = player.getViewDirection()
                    const raycast = player.dimension.getEntitiesFromRay(headlocation, viewdir, {
                        maxDistance: 10
                    })
                    if (raycast.length > 1) {
                        if (raycast[1].entity.typeId === "minecraft:player") {
                            player.runCommand(`inputpermission ${raycast[1].entity} movement enabled`)
                        }
                    }
                } else if (response.selection === 3) {
                    player.runCommand("effect @s invisibility infinite 255 true")
                } else if (response.selection === 4) {
                    player.runCommand("effect @s clear invisibility")
                } else if (response.selection === 5) {
                    const headlocation = player.getHeadLocation()
                    const viewdir = player.getViewDirection()
                    const raycast = player.dimension.getEntitiesFromRay(headlocation, viewdir, {
                        maxDistance: 10
                    })
                    if (raycast.length > 1) {
                        const message1 = new MessageFormData()
                            .title("Reponse.com/raycast.html")
                            .body("Entidade: " + raycast[1].entity.typeId)
                            .button1("Fechar")
                            .button2("OK")
                        message1.show(player)
                    }
                } else if (response.selection === 6) {
                    const emergency = new ModalFormData()
                        .title("Emergency Launcher")
                        .textField("Message", "Emergency message", "Emergency")
                        .toggle("Attention, this stop all player on server for alert of emergency, your sure?", false)
                        .submitButton("Launch alert in all the server")
                    emergency.show(player).then((ereponse) => {
                        if (ereponse.canceled) return
                        if (ereponse.formValues[1] === true) {
                            player.runCommand("title @a title " + ereponse.formValues[0])
                            player.runCommand("tp @a @s")
                        }
                    })
                } else if (response.selection === 7) {
                    player.runCommand("gamerule sendcommandfeedback false")
                    player.runCommand("gamerule commandblockoutput false")
                } else if (response.selection === 8) {
                    player.runCommand("gamerule sendcommandfeedback true")
                    player.runCommand("gamerule commandblockoutput true")
                } else if (response.selection === 9) {
                    const giver = new ModalFormData()
                        .title("Dar um item")
                        .textField("Item", "Example: stick")
                        .slider("Quantidade", 1, 64, 1)
                        .submitButton("Dar o item")
                    giver.show(player).then((greponse) => {
                        if (greponse.canceled) return
                        player.runCommand(`give @s ${greponse.formValues[0]} ${greponse.formValues[1]}`)
                    })
                } else if (response.selection === 10) {
                    const headlocation = player.getHeadLocation()
                    const viewdir = player.getViewDirection()
                    const raycast = player.dimension.getEntitiesFromRay(headlocation, viewdir, {
                        maxDistance: 10
                    })
                    if (raycast.length > 1) {
                        raycast[1].entity.applyDamage(1000)
                    }
                } else if (response.selection === 11) {
                    const headlocation = player.getHeadLocation()
                    const viewdir = player.getViewDirection()
                    const raycast = player.dimension.getEntitiesFromRay(headlocation, viewdir, {
                        maxDistance: 10
                    })
                    if (raycast.length > 1) {
                        raycast[1].entity.remove()
                    }
                } else if (response.selection === 12) {
                    const giver = new ModalFormData()
                        .title("Efeitos")
                        .dropdown("Effect", ["Regeneration", "Speed", "Haste", "Strength", "Resistance", "Nigth Vision", "Jump Boost", "Health Boost", "Clear"])
                        .slider("Segundos (se o efeito for clear nao funciona", 1, 100, 1)
                        .toggle("Infinite (se o efeito for clear nao funciona)", false)
                        .submitButton("Dar o efeito")
                    giver.show(player).then((greponse) => {
                        if (greponse.canceled) return
                        const effect = greponse.formValues[0]
                        const segundos = greponse.formValues[1]
                        const infinite = greponse.formValues[2]
                        if (effect === 0) {
                            if (infinite === true) {
                                player.runCommand("effect @s regeneration infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s regeneration ${segundos} 255 true`)
                            }
                        } else if (effect === 1) {
                            if (infinite === true) {
                                player.runCommand("effect @s speed infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s speed ${segundos} 255 true`)
                            }
                        } else if (effect === 2) {
                            if (infinite === true) {
                                player.runCommand("effect @s haste infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s haste ${segundos} 255 true`)
                            }
                        } else if (effect === 3) {
                            if (infinite === true) {
                                player.runCommand("effect @s strength infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s strength ${segundos} 255 true`)
                            }
                        } else if (effect === 4) {
                            if (infinite === true) {
                                player.runCommand("effect @s resistance infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s resistance ${segundos} 255 true`)
                            }
                        } else if (effect === 5) {
                            if (infinite === true) {
                                player.runCommand("effect @s nigth_vision infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s nigth_vision ${segundos} 255 true`)
                            }
                        } else if (effect === 6) {
                            if (infinite === true) {
                                player.runCommand("effect @s jump_boost infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s jump_boost ${segundos} 255 true`)
                            }
                        } else if (effect === 7) {
                            if (infinite === true) {
                                player.runCommand("effect @s health_boost infinite 255 true")
                            } else if (infinite === false) {
                                player.runCommand(`effect @s health_boost ${segundos} 255 true`)
                            }
                        } else if (effect === 8) {
                            player.runCommand("effect @s clear")
                        }
                    })
                } else if (response.selection === 13) {
                    const message2 = new MessageFormData()
                        .title("Reponse.com/nuncaaceitoutchat.html")
                        .body("Porque se aceitasse seria blockeado pois a mojang blockeou o aceso au tchat dos mods")
                        .button1("Fechar")
                        .button2("OK")
                    message2.show(player)
                } else if (response.selection === 14) {
                    const message3 = new MessageFormData()
                        .title("Reponse.com/nuncaaceitouacentos.html")
                        .body("Porque se aceitasse o sistema de criacao da mojang daria erros")
                        .button1("Fechar")
                        .button2("OK")
                    message3.show(player)
                }
            })
        }
    }
})
```