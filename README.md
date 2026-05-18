# ♟️ Jogo de Damas — Java Puro

Projeto de estudo desenvolvido com o objetivo de implementar um **jogo de damas funcional via terminal**, utilizando apenas Java puro, sem dependências externas.

---

## 📋 Sobre o Projeto

O jogo segue as regras clássicas das damas brasileiras para dois jogadores, rodando inteiramente no console. O projeto foi criado como exercício acadêmico para praticar conceitos de orientação a objetos, estruturas de dados e algoritmos de busca em Java.

---

## 🗂️ Estrutura do Projeto

```
JogoDama/
├── src/
│   └── jogodama/
│       ├── JogoDama.java        # Ponto de entrada (main)
│       ├── PartidaDama.java     # Lógica principal da partida
│       ├── Jogador.java         # Representação do jogador
│       ├── Peca.java            # Representação de uma peça
│       ├── PecaJogador.java     # Associação entre peça e jogador
│       └── Captura.java        # Lógica de capturas e encadeamento
├── bin/                         # Classes compiladas
├── .classpath
└── .project
```

---

## 📐 Diagrama de Classes

```mermaid
classDiagram
    class JogoDama {
        +main(args: String[]) void
        +comecarJogo() void
        +atualizarJogo() void
    }

    class PartidaDama {
        -jogadores: Map~Byte, Jogador~
        -tabuleiro: PecaJogador[][]
        +addPeca(jogador: Jogador, corPeca: String, linha: byte, coluna: byte) PecaJogador
        +iniciarPartida() void
        +jogar() string
        -capturarPeca() void
        -validarPecaCaptura() void
        -moverPeca(peca: string, destino: String) string
        -validarPartida() string
    }

    class Jogador {
        -apelido: string
        -pecasCapturadas: byte
        +descricao() string
    }

    class PecaJogador {
        -jogador: Jogador
        -peca: Peca
        -pos: string
        +descricao() string
        +setPos() void
        +getPos() string
    }

    class Peca {
        -dama: boolean
        -cor: String
        +descricao() string
        +setDama() void
    }

    class Captura {
        -pecaCapturada: PecaJogador
        -localDestino: int[]
        -jogadasPossiveis: int
        -proxCaptura: List~Captura~
        +getPecaCapturada() PecaJogador
        +getLocalDestino() int[]
        +setProxCaptura() void
        +getProxCaptura() List~Captura~
        +buscarMelhorJogada() void
    }

    JogoDama --> PartidaDama
    PartidaDama --> Jogador
    PartidaDama o-- PecaJogador
    PecaJogador --> Jogador
    PecaJogador --> Peca
    PartidaDama --> Captura
```

---

## 🧩 Classes e Responsabilidades

### `JogoDama`
Classe principal com o método `main`. Inicializa o `Scanner`, cria uma partida e chama o loop de jogo de forma recursiva via `atualizarJogo()`.

### `PartidaDama`
Núcleo do jogo. Gerencia:
- O tabuleiro 8×8 (`PecaJogador[][]`)
- O turno dos jogadores
- Movimentação e validação de peças
- Promoção a dama
- Busca e encadeamento de capturas obrigatórias
- Avaliação de fim de partida (vitória ou empate)

### `Jogador`
Armazena o apelido do jogador e o contador de peças capturadas. O vencedor é determinado ao capturar 12 peças adversárias.

### `Peca`
Representa uma peça do tabuleiro com sua cor e estado (peça normal ou dama). A promoção a dama é feita via `setDama()`.

### `PecaJogador`
Associa uma `Peca` a um `Jogador` e mantém sua posição atual no tabuleiro. Fornece o método `validarPeca()` para verificar a posse da peça.

### `Captura`
Modela uma jogada de captura, contendo:
- A peça adversária capturada
- O destino após a captura
- A lista de próximas capturas encadeadas
- A lógica de `buscarMelhorJogada()` para selecionar o caminho com mais capturas (captura obrigatória máxima)

---

## 🎮 Como Jogar

### Pré-requisitos
- Java JDK 8 ou superior instalado
- Terminal / Prompt de Comando

### Compilação

```bash
cd JogoDama
javac -d bin src/jogodama/*.java
```

### Execução

```bash
java -cp bin jogodama.JogoDama
```

### Fluxo de Jogo

1. Cada jogador informa seu **apelido** e a **cor das peças**
2. A cada turno, o jogador digita as coordenadas de **origem** e **destino** da peça
3. As coordenadas seguem o formato `[linha][coluna]`, onde:
   - Linha: `1` a `8`
   - Coluna: `A` a `H`
   - Exemplo: `2B` → linha 2, coluna B
4. Capturas são **obrigatórias** e, quando encadeadas, o sistema seleciona automaticamente o caminho que captura mais peças

---

## 📏 Regras Implementadas

| Regra | Status |
|---|---|
| Tabuleiro 8×8 | ✅ |
| Movimentação diagonal | ✅ |
| Captura obrigatória | ✅ |
| Captura múltipla encadeada | ✅ |
| Captura máxima obrigatória | ✅ |
| Promoção a dama | ✅ |
| Vitória ao capturar 12 peças | ✅ |
| Empate após 10 movimentos sem captura | ✅ |

---

## ⚠️ Limitações Conhecidas

- A dama possui mobilidade limitada (movimento de apenas uma casa na diagonal), sem o deslizamento livre das regras oficiais brasileiras
- Não há interface gráfica — o jogo roda exclusivamente no terminal
- O tabuleiro é exibido de forma textual simples

---

## 🛠️ Tecnologias

- **Java** (JDK 8+)
- **Eclipse IDE** (estrutura de projeto `.classpath` / `.project`)

---

## 👨‍🎓 Contexto Acadêmico

Projeto desenvolvido como trabalho de estudo no curso da **UNIFAJ** (Centro Universitário Nossa Senhora Aparecida), com foco na prática de programação orientada a objetos em Java.
