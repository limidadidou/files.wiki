# A Floresta Magica

## Executar

Abre o ficheiro `lovefloresta.love` com Love2D, ou arrasta-o para o executavel do Love.

## Objetivo

Move o explorador pela floresta e fala com os tres guardioes:

- **WASD** ou **setas**: mover
- **E** ou **Espaco**: iniciar um quiz perto do guardiao
- **1**, **2**, **3**, **4**: responder
- **Enter**: fechar o quiz
- **Esc**: fechar o quiz ou sair
- **C**: criar um quiz personalizado depois de terminar os quizzes
- No criador: **Tab** muda de campo, **Esquerda/Direita** escolhem a resposta correta e **Enter** guarda

Responde corretamente aos tres quizzes para libertar a floresta magica. Os quizzes criados ficam guardados pelo Love2D e ganham o seu proprio guardiao na proxima partida.
# 🌳 Wiki Oficial de Modding - Floresta Mágica (LÖVE 2D)

Bem-vindo à **Wiki de Modding** da Floresta Mágica! Este guia explica como criar mods utilizando o sistema universal de injeção de dados (`mods.lua`), permitindo modificar o jogador, adicionar guardiões, árvores, itens, alterar o comportamento do jogo e até reproduzir sons personalizados.

---

## 📂 1. Estrutura do Sistema de Mods

O motor do jogo (`main.lua`) exporta automaticamente uma tabela chamada **`gameData`** com todas as referências do mundo e do jogador quando o jogo arranca. O teu mod deve ser um ficheiro chamado **`mods.lua`** colocado na mesma pasta do jogo.

O modelo base de qualquer mod em Lua deve seguir esta estrutura:

```lua
local Mod = {}
local jogo = nil

-- Função executada automaticamente quando o jogo arranca
function Mod.init(gameData)
    jogo = gameData
    -- Aqui colocas as tuas modificações no mundo (jogador, árvores, guardiões, etc.)
end

-- Função opcional para detetar quando o jogador prime uma tecla
function Mod.keypressed(key)
    if key == "p" then
        -- O que acontece ao pressionar a tecla P
    end
end

return Mod
```
# 🛠️ 2. O Que Podes Modificar (`gameData`)
Através da tabela `gameData` que o main.lua envia, tens acesso direto a todos os elementos internos do jogo:

| Propriedade | O que faz / O que contém | Exemplo de Uso |
| :--- | :--- | :--- |
| `jogo.player` | Tabela com a posição (x, y), raio (r), velocidade (speed) e ângulo do jogador. | `jogo.player.speed = 300` |
| `jogo.guardians` | Lista (tabela) de todos os guardiões e respetivos quizzes. | `table.insert(jogo.guardians, { ... })` |
| `jogo.quizzes` | Lista de perguntas e respostas dos quizzes. | `table.insert(jogo.quizzes, { ... })` |
| `jogo.trees` | Lista de árvores desenhadas no mapa. | `table.insert(jogo.trees, { x=100, y=200, s=40, phase=1 })` |
| `jogo.particles` | Lista de partículas de ambiente a flutuar. | `table.insert(jogo.particles, { ... })` |
| `jogo.state` | Estado atual do jogo (won, time, quiz, creator). | `jogo.state.time = 0` |
| `jogo.settings` | Resolução do jogo (width, height). | Largura: `jogo.settings.width` |
| `jogo.love` | Acesso direto às APIs do motor LÖVE 2D. | `jogo.love.audio.newSource(...)` numa tabela |
# ⚡ Guia de Eventos do Sistema de Mods (Floresta Mágica)

O sistema de modding da *Floresta Mágica* utiliza ganchos (*hooks*) de ciclo de vida e eventos em Lua para permitir que o ficheiro `mods.lua` interaja em tempo real com o motor do jogo. 

Esta referência explica os três principais eventos disponíveis para os criadores de mods.

---

## 1. `Mod.init(gameData)`
* **Quando é executado:** Uma única vez, exatamente no momento em que o jogo arranca e o mod é carregado com sucesso.
* **O que recebe:** A tabela global `gameData`, que contém todas as referências cruciais do jogo (jogador, árvores, guardiões, quizzes, definições e APIs do LÖVE).
* **Para que serve:** 
  * Inicializar variáveis globais do mod.
  * Modificar parâmetros iniciais do jogo (ex: velocidade do jogador, estatísticas).
  * Injetar novos elementos estáticos no mundo (ex: adicionar árvores, guardiões ou partículas iniciais).

```lua
function Mod.init(gameData)
    jogo = gameData
    jogo.player.speed = 250 -- Altera a velocidade inicial
    print("Mod inicializado com sucesso!")
end
```
## 2. `Mod.update(dt)`
* Quando é executado: Continousamente, a cada frame do jogo (geralmente 60 vezes por segundo).
* O que recebe: O parâmetro dt (delta time), que representa o tempo em segundos decorrido desde o último frame.
* Para que serve:
  * Criar lógicas dinâmicas em tempo real (ex: temporizadores, contadores de tempo de jogo).
  * Gerir físicas personalizadas, áreas de colisão, campos de força ou armadilhas magnéticas.
  * Spawners automáticos que geram entidades ou partículas de forma contínua com base no tempo.
## 3. `Mod.keypressed(key)`
* Quando é executado: Assincronamente, disparado sempre que o jogador prime uma tecla física no teclado.
* O que recebe: Uma string contendo o nome da tecla pressionada (ex: `"p"`, `"space"`, `"escape"`)
* Para que serve:
  * Capturar atalhos e comandos criados pelo mod (ex: carregar numa tecla para ativar um superpoder, tocar um som digital ou abrir menus personalizados).
  * Detetar interações baseadas em eventos de input do utilizador.
# 💡 3. Exemplos Práticos de Mods
## Exemplo A: Mod de Super Velocidade e Nova Árvore
Este mod altera a velocidade do jogador para `300` e coloca uma árvore gigante no centro do mapa:
```lua
local Mod = {}

function Mod.init(jogo)
    -- Aumentar a velocidade do jogador
    jogo.player.speed = 300

    -- Adicionar uma árvore personalizada
    table.insert(jogo.trees, {
        x = 480,
        y = 300,
        s = 55, -- Tamanho/escala
        phase = 2.0
    })
end

return Mod
```
## Exemplo B: Mod de um Novo Guardião e Pergunta
Para adicionar um novo desafio ao mapa, tens de adicionar o quiz na lista e logo de seguida criar o guardião correspondente a apontar para esse quiz:
```lua
local Mod = {}

function Mod.init(jogo)
    -- 1. Criar um novo quiz na posição 4
    table.insert(jogo.quizzes, {
        name = "Guardiao do Codigo",
        question = "Qual motor de jogo estamos a usar?",
        answers = {"A - Unity", "B - LÖVE 2D", "C - Unreal", "D - Godot"},
        correct = 2
    })

    -- 2. Adicionar o guardião físico no mapa associado ao quiz 4
    table.insert(jogo.guardians, {
        x = 700,
        y = 200,
        color = { 255, 150, 50 }, -- Cor laranja/dourada
        quiz = 4,
        solved = false,
        phase = 1.0
    })
end

return Mod
```
## Exemplo C: Mod com Áudio Digital na Tecla `P`
Este mod gera um efeito sonoro de sineta diretamente por código (sem precisar de ficheiros externos) e toca-o sempre que o jogador prime a tecla `P`:
```lua
local Mod = {}
local meuSom = nil

function Mod.init(jogo)
    -- Gerar onda sonora digital por código (Nota musical Ré5)
    local sampleRate = 44100
    local duration = 0.4
    local samples = math.floor(duration * sampleRate)
    local soundData = jogo.love.sound.newSoundData(samples, sampleRate, 16, 1)
    
    for i = 0, samples - 1 do
        local t = i / sampleRate
        local envelope = 1 - (i / samples)
        local sample = math.sin(2 * math.pi * 587.33 * t) * envelope * 0.4
        soundData:setSample(i, sample)
    end
    
    meuSom = jogo.love.audio.newSource(soundData, "static")
end

function Mod.keypressed(key)
    if key == "p" then
        if meuSom then
            meuSom:stop()
            meuSom:play()
            print("Mod: Tecla P pressionada! Som reproduzido.")
        end
    end
end

return Mod
```
## Exemplo D: Mod com particulas
Este mod cria particulas e arvores muito grandes:
```lua
local Mod={}
function Mod.init(jogo)
    jogo.player.speed=400
    table.insert(jogo.trees, {
        x = 480,
        y = 300,
        s = 150, -- Tamanho/escala
        phase = 2.0
    })
    for i = 1, 20 do
        table.insert(jogo.particles, {
            x = math.random(0, 960),
            y = math.random(0, 600),
            r = math.random(50, 5), -- Partículas um pouco maiores e mais brilhantes
            phase = math.random() * 6
        })
    end
    print("Mod Addded!!!")
end
return Mod
```
## Exemplo E: Mod com campo de repulsão magnético de repulsão
Este mod cria um campo de repulsão magnética:
```lua
local Mod = {}
local jogo = nil
function Mod.update(dt)
    -- Se o jogador se aproximar demasiado de uma coordenada secreta (ex: x=500, y=300)
    local distancia = math.sqrt((jogo.player.x - 500)^2 + (jogo.player.y - 300)^2)
    if distancia < 100 then
        -- Repelir o jogador (Efeito de campo de força)
        jogo.player.x = jogo.player.x + 2
    end
end
return Mod
```
# 🚀 4. Como Instalar e Testar o teu Mod
1. Cria um ficheiro de texto na pasta `%appdata%\LOVE\lovefloresta`.
2. Renomeia-o `mods.lua`.
3. Cola o código do teu mod lá dentro e guarda o ficheiro.
4. Executa o jogo através da linha de comandos (`lovec lovefloresta.love` ou `love lovefloresta.love` ou arrastando a pasta para o atalho do LÖVE).