# What is
js.js is an javascript library that let you do multiple choses
### **Comandos Gerais**

*   `editar(true)` — Define se é possível editar a página (normalmente utiliza o valor `inherit`). Substitui `true` por um valor booleano (`true` ou `false`).
*   `recaptcha()` — Cria um reCAPTCHA (inclui no final o código HTML gerado).
*   `copiar(texto)` — Copia um texto para a área de transferência. **Atenção:** para funcionar, tem de estar associado a um botão HTML devido às regras do navegador; também não funciona em páginas `about:blank`.
*   `dizer(texto)` — Diz um texto em voz alta.
*   `background(cor)` — Altera a cor de fundo (*background*).
*   `calc.tipoDeCalculo(primeiroNumero, segundoNumero)` — Efetua um cálculo matemático com base no tipo escolhido.
*   `assestente(lingua)` — Atua como um assistente vocal, repetindo aquilo que disseste na língua selecionada.
*   `new personagem(nome, idade, sexo)` — Cria um novo personagem.
    *   *Nota:* Depois de criares o personagem (ou se o guardaste numa variável com `var`), podes aceder aos seus dados usando: `variavel.oNome()`, `variavel.aIdade()` ou `variavel.oSexo()`.
*   `filmar()` — Permite iniciar a gravação daquilo que escolheres. Bom filme!
*   `números(número)` — Escreve todos os números de 0 até ao número indicado. *(Atenção: começa a contar do 0! Se queres ir até 10, deves introduzir 11).*
*   `moedas(número)` — Define um valor monetário para ser utilizado noutros comandos.
*   `hack()` — Faz uma pausa no depurador (*debugger*).
*   `beepstart(tempo)` — Emite um som de aviso (*beep*) com a duração em segundos indicada em `tempo`.
*   `speak(texto, lingua)` — Lê o texto introduzido utilizando a língua especificada.
*   `abrirjanelaescrita(texto)` — Abre uma nova janela no navegador contendo o texto que escreveste.
*   `tradutor(json, texto)` — Traduz o texto com base no dicionário JSON fornecido.

---

### **Tilematrix**

*   `tilematrix(carta)` — Permite visualizar a sala construída através de um mapa de códigos:
    *   `0` = Passagem
    *   `1` = Parede
    *   `2` = Saída
    *   `3` = Porta com chave
    *   `4` = Spawn
    *   `6` = Mar
    *   `7` = Chave
*   `jogar(carta)` — Permite entrar e jogar no mapa/sala que criaste e verificaste com o `tilematrix`.

---

### **Tradutor Maluco**

*   `tradutormaluco(texto)` — Transforma um texto normal numa "maluquice" (pode ser combinado com outros comandos) usando o seguinte dicionário de substituição:
    *   `e` = `vspçqn qovn`
    *   `b` = `vaefjvinj din evnefaeivçcbvçzfibiijzn`
    *   `q` = `àçzebj,zkoanj bvaeojcnzofdczhfv zlfoeboidnlzq`
    *   `a` = `Hacker in action`
    *   `g` = `Your pc is hacked`
    *   `d` = `!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!`
    *   `t` = `I like "t"`

---

### **Comandos com Sintaxe Especial**

*   `testarvelocidade(() => comando)` — Testa (em microssegundos) a velocidade que o navegador demora a executar um determinado comando.
*   `await verconteudo()` — Vê o conteúdo de um ficheiro. Utiliza-se em conjunto com outros comandos (ex: `write(await verconteudo())`).

---

### **Manipulação de Listas e Ficheiros**

*   `multiplic(lista, número)` — Modifica todos os elementos de uma lista multiplicando-os pelo número indicado.
*   `par(lista)` — Filtra uma lista, guardando apenas os números pares numa nova lista.
*   `impare(lista)` — Filtra uma lista, guardando apenas os números ímpares numa nova lista.
*   `pong()` — Executa uma animação interativa do famoso jogo Pong.
*   `modificarficheiro(texto)` — Modifica o conteúdo de um ficheiro com o texto introduzido.

---

### **Filescan**

*   `filescan.element()` — Cria um elemento gráfico para analisar ficheiros.
*   `filescan.scan()` — Faz o scan de um ficheiro num dos seguintes formatos suportados: `mp4`, `png`, `jpeg`, `webm`, `pdf`.
*   `gigantscale()` — Aumenta drasticamente o tamanho da imagem analisada.

---

### **Montagem**

*   `montagem.start()` — Cria uma cópia da imagem obtida através do `filescan.scan()`, permitindo aplicar as seguintes operações em cima:
    *   `montagem.head()` — Adiciona uma cabeça à imagem.
    *   `montagem.circlestroke(x, y, raio, cor)` — Desenha o contorno de uma circunferência nas coordenadas `x` e `y`, com o raio e cor especificados.
    *   `montagem.circlefill(x, y, raio, cor)` — Desenha um círculo preenchido nas coordenadas `x` e `y`, com o raio e cor especificados.
    *   `montagem.texto(texto, x, y, cor)` — Insere texto nas coordenadas `x` e `y` com a cor escolhida.

---

### **Elementos de Ecrã**

*   `mover()` — Faz com que o elemento siga os movimentos do rato.
*   `transformar(texto)` — Altera o texto do elemento atual para um novo texto.
*   `circulo()` — Faz rodar todos os elementos já criados no site (seja através de `filescan`, `montagem` ou `write`).
*   `write(texto)` — Escreve no ecrã o texto indicado.
*   `clear()` — Apaga tudo o que foi criado (seja com `filescan`, `montagem` ou `write`).
*   `droptext()` — Coloca no ecrã o texto que arrastaste (*dropped*).
*   `dropfile()` — Coloca no ecrã o conteúdo do ficheiro que arrastaste (*dropped*).

---

### **Dados e Armazenamento**

*   `new dado(nome, valor)` — Cria um novo dado.
*   `ver(dado)` — Mostra o valor do dado.
*   `remover(dado)` — Apaga o dado criado.
*   `savejsonstrorage(nome, data)` — Guarda o conteúdo de um objeto no armazenamento local, utilizando a chave indicada em `nome` e os dados em formato JSON em `data`.
*   `objectstorage(storagename)` — Recupera e visualiza o objeto JSON guardado com o nome correspondente (pode ser usado noutros comandos).

---

> ⚠️ **ATENÇÃO IMPORTANTE:**
> * O texto deve estar sempre entre aspas (`""`).
> * Os números escrevem-se sem aspas (ex: `123`).
> * Os comandos escrevem-se sem aspas, **mas** não deves colocar comandos dentro de outros comandos já criados para evitar confusões 😵‍💫😵‍💫 (exceto nos casos expressamente indicados).