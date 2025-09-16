# Super Trunfo de Cidades - Desafio de Programação em C

Este repositório contém a solução para um desafio de programação em C dividido em três níveis, com o objetivo de criar uma versão simplificada do jogo Super Trunfo, focado em dados de cidades.

## Estrutura do Projeto

O projeto é composto por três arquivos `.c`, cada um correspondendo a um nível do desafio:

1.  `super_trunfo.c` - **Nível Novato**
2.  `super_trunfo_aventureiro.c` - **Nível Aventureiro**
3.  `super_trunfo_mestre.c` - **Nível Mestre**

---

### 1. Nível Novato (`super_trunfo.c`)

**Objetivo:** Criar a base do jogo, permitindo o cadastro de duas cartas.

**Funcionalidades:**
-   Solicita ao usuário que insira os dados de duas cartas (Estado, Código, Nome da Cidade, População, Área, PIB e Pontos Turísticos).
-   Armazena as informações em variáveis.
-   Exibe os dados cadastrados de forma organizada na tela.

### 2. Nível Aventureiro (`super_trunfo_aventureiro.c`)

**Objetivo:** Aprimorar o programa adicionando cálculos de atributos derivados.

**Funcionalidades:**
-   Mantém todas as funcionalidades do Nível Novato.
-   **Calcula e exibe a Densidade Populacional** (População / Área).
-   **Calcula e exibe o PIB per Capita** (PIB / População).

### 3. Nível Mestre (`super_trunfo_mestre.c`)

**Objetivo:** Implementar a lógica de comparação e batalha entre as cartas.

**Funcionalidades:**
-   Mantém todas as funcionalidades dos níveis anteriores.
-   Utiliza `unsigned long int` para a população, permitindo números maiores.
-   **Calcula o "Super Poder"** de cada carta, uma métrica que combina todos os seus atributos numéricos.
-   **Compara as duas cartas** atributo por atributo, incluindo o Super Poder.
-   Exibe qual carta venceu em cada comparação (1 para vitória da Carta 1, 0 para vitória da Carta 2).

---

## Como Compilar e Executar

Para compilar e executar os programas, você precisará de um compilador C, como o **GCC**, instalado em seu sistema.

Abra o seu terminal ou prompt de comando e siga os passos abaixo.

### Passos

1.  **Clone o repositório** (se ainda não o fez):
    ```bash
    git clone https://github.com/Gomesamatheus/Super_Trunfo_Estacio.git
    cd Super_Trunfo_Estacio
    ```

2.  **Escolha o nível que deseja executar** e use o comando de compilação correspondente:

    -   **Para o Nível Novato:**
        ```bash
        gcc super_trunfo.c -o super_trunfo_novato
        ```

    -   **Para o Nível Aventureiro:**
        ```bash
        gcc super_trunfo_aventureiro.c -o super_trunfo_aventureiro
        ```

    -   **Para o Nível Mestre:**
        ```bash
        gcc super_trunfo_mestre.c -o super_trunfo_mestre
        ```

3.  **Execute o programa compilado**:

    -   **No Windows:**
        ```bash
        .\super_trunfo_novato.exe
        .\super_trunfo_aventureiro.exe
        .\super_trunfo_mestre.exe
        ```

    -   **No Linux ou macOS:**
        ```bash
        ./super_trunfo_novato
        ./super_trunfo_aventureiro
        ./super_trunfo_mestre
        ```

Após a execução, o programa solicitará a entrada de dados das cartas diretamente no terminal.
