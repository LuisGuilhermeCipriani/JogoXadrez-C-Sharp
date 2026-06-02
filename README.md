# ♟️ Jogo de Xadrez em C#

Implementação completa de um jogo de xadrez em **C#** utilizando **Programação Orientada a Objetos (POO)**.

O projeto simula uma partida de xadrez diretamente no console, contemplando as regras fundamentais e especiais do jogo, incluindo **Xeque**, **Xeque-Mate**, **Roque**, **En Passant** e **Promoção de Peão**.

---

## 📖 Sobre o Projeto

Este projeto foi desenvolvido com o objetivo de aplicar conceitos avançados de orientação a objetos e lógica de programação através da implementação das regras oficiais do xadrez.

A aplicação realiza o gerenciamento completo da partida, validando movimentos, controlando turnos, detectando situações de xeque e impedindo jogadas inválidas.

---

## ✨ Funcionalidades

### ♜ Regras Básicas

- Movimentação de todas as peças
- Controle automático de turnos
- Captura de peças adversárias
- Validação de movimentos permitidos
- Tratamento de jogadas inválidas
- Controle das peças capturadas

### ♚ Regras Avançadas

- Detecção de Xeque
- Detecção de Xeque-Mate
- Impedimento de movimentos que deixem o rei em xeque

### ♟️ Regras Especiais

- ✅ Roque Pequeno (Kingside Castling)
- ✅ Roque Grande (Queenside Castling)
- ✅ En Passant
- ✅ Promoção de Peão

### 🖥️ Interface

- Exibição do tabuleiro no console
- Destaque visual para movimentos possíveis
- Exibição de peças capturadas
- Informações sobre turno e jogador atual

---

## 🛠️ Tecnologias Utilizadas

- C#
- .NET
- Aplicação Console
- Programação Orientada a Objetos (POO)

---

## 📚 Conceitos Aplicados

O desenvolvimento deste projeto envolveu diversos conceitos fundamentais e avançados:

- Encapsulamento
- Herança
- Polimorfismo
- Abstração
- Classes Abstratas
- Composição
- Enumerações
- Tratamento de Exceções
- Matrizes
- Coleções
- Regras de Negócio
- Separação de Responsabilidades

---

## 📂 Estrutura do Projeto

```text
JogoXadrez-C-Sharp
│
├── Tabuleiro/
│   ├── Cor.cs
|   ├── Peca.cs
│   ├── Posicao.cs
│   ├── Tabuleiro.cs
│   └── TabuleiroException.cs
│
├── Xadrez/
│   ├── Bispo.cs
│   ├── Cavalo.cs
│   ├── Dama.cs
│   ├── PartidaDeXadrez.cs
│   ├── Peao.cs
│   ├── PosicaoXadrez.cs
│   ├── Rei.cs
│   └── Torre.cs
│
├── Program.cs
├── Tela.cs
│
└── README.md
```

---

## 🚀 Como Executar

### Pré-requisitos

Instale o SDK do .NET:

```bash
dotnet --version
```

### Clonar o repositório

```bash
git clone https://github.com/LuisGuilhermeCipriani/JogoXadrez-C-Sharp.git
```

### Entrar na pasta do projeto

```bash
cd JogoXadrez-C-Sharp
```

### Executar a aplicação

```bash
dotnet run
```

---

## 🎮 Exemplo de Execução

```text
8 T C B D R B C T
7 P P P P P P P P
6 - - - - - - - -
5 - - - - - - - -
4 - - - - - - - -
3 - - - - - - - -
2 P P P P P P P P
1 T C B D R B C T
  a b c d e f g h

Peças capturadas:
Brancas: []
Pretas: []

Turno: 1
Aguardando jogada: Branca

Origem:
```

---

## 🏗️ Principais Desafios

Durante o desenvolvimento, alguns dos desafios mais relevantes foram:

- Implementar corretamente as regras especiais do xadrez.
- Garantir que movimentos inválidos fossem bloqueados.
- Detectar situações de xeque e xeque-mate.
- Simular jogadas temporárias para validação de estados do jogo.
- Organizar o código utilizando princípios de orientação a objetos.

---

## 🎯 Objetivos de Aprendizado

Este projeto foi criado para praticar:

- Desenvolvimento em C#
- Programação Orientada a Objetos
- Estruturação de projetos
- Modelagem de domínio
- Implementação de regras complexas de negócio
- Manipulação de matrizes bidimensionais

---

## 👨‍💻 Autor

### Luís Guilherme Cipriani

GitHub:  
🔗 https://github.com/LuisGuilhermeCipriani

LinkedIn:  
🔗 https://www.linkedin.com/in/lu%C3%ADsguilhermecipriani/

---

## ⭐ Contribuições

Sugestões, melhorias e correções são bem-vindas.

---

## 📄 Licença

Este projeto foi desenvolvido para fins educacionais e de estudo.
