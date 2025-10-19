# 🧩 Tic-Tac-Toe (Jogo da Velha) — 2 Jogadores

Um jogo da velha simples e funcional para **dois jogadores humanos**, desenvolvido em **Python 3** e executado diretamente no terminal.  
Ideal para praticar lógica de programação, estruturas condicionais e controle de fluxo.

---

## 🕹️ Demonstração

1 | 2 | 3
---+---+---
4 | 5 | 6
---+---+---
7 | 8 | 9

yaml
Copiar código

Os jogadores se alternam digitando um número de 1 a 9 para jogar na posição desejada.  
O jogo detecta automaticamente **vitória**, **empate** e oferece a opção de **jogar novamente**.

---

## 🚀 Execução

Para rodar o jogo, salve o código abaixo em um arquivo chamado `tictactoe_p.py` e execute no terminal:

```bash
python3 tictactoe_p.py
⚠️ É necessário ter o Python 3.8 ou superior instalado.

📜 Código Fonte
python
Copiar código
#!/usr/bin/env python3
"""
Tic-Tac-Toe (Jogo da Velha) — 2 Jogadores
Execução: python tictactoe_p.py
Controles: digite um número de 1 a 9 para jogar na posição indicada.
Layout das posições:

  1 | 2 | 3
 ---+---+---
  4 | 5 | 6
 ---+---+---
  7 | 8 | 9
"""

from typing import List, Optional

EMPTY = " "
PLAYERS = ("X", "O")
Board = List[str]

def novo_tabuleiro() -> Board:
    return [EMPTY] * 9

def imprimir_tabuleiro(b: Board) -> None:
    def cell(i: int) -> str:
        return b[i] if b[i] != EMPTY else str(i + 1)
    linha = lambda r: f" {cell(3*r)} | {cell(3*r+1)} | {cell(3*r+2)} "
    sep = "---+---+---"
    print("\n" + linha(0) + f"\n{sep}\n" + linha(1) + f"\n{sep}\n" + linha(2) + "\n")

def vencedor(b: Board) -> Optional[str]:
    linhas = [
        (0,1,2),(3,4,5),(6,7,8),  # linhas
        (0,3,6),(1,4,7),(2,5,8),  # colunas
        (0,4,8),(2,4,6)           # diagonais
    ]
    for a,c,d in linhas:
        if b[a] != EMPTY and b[a] == b[c] == b[d]:
            return b[a]
    return None

def cheio(b: Board) -> bool:
    return all(c != EMPTY for c in b)

def jogada_valida(b: Board, pos: str) -> bool:
    return pos.isdigit() and 1 <= int(pos) <= 9 and b[int(pos)-1] == EMPTY

def turno_jogador(b: Board, jogador: str) -> None:
    while True:
        pos = input(f"Jogador {jogador}, escolha a posição (1-9): ").strip()
        if jogada_valida(b, pos):
            b[int(pos) - 1] = jogador
            break
        print("⚠️  Entrada inválida. Escolha um número livre de 1 a 9.")

def partida() -> None:
    print("\n=== Tic-Tac-Toe • 2 Jogadores ===")
    b = novo_tabuleiro()
    jogador_idx = 0  # 0 -> X, 1 -> O
    imprimir_tabuleiro(b)

    while True:
        jogador = PLAYERS[jogador_idx]
        turno_jogador(b, jogador)
        imprimir_tabuleiro(b)

        win = vencedor(b)
        if win:
            print(f"🎉 Jogador {win} venceu!")
            break
        if cheio(b):
            print("🤝 Empate!")
            break

        jogador_idx = 1 - jogador_idx  # alterna X <-> O

def main() -> None:
    try:
        while True:
            partida()
            de_novo = input("\nJogar novamente? (s/n): ").strip().lower()
            if de_novo != "s":
                print("Até a próxima! 👋")
                return
    except KeyboardInterrupt:
        print("\nSaindo… 👋")

if __name__ == "__main__":
    main()
🧠 Funcionalidades
Interface simples via terminal

Alternância automática entre os jogadores

Validação de jogadas e mensagens de erro

Detecção automática de vitória e empate

Opção de repetir a partida

Tratamento de interrupção (Ctrl+C)

👨‍💻 Autor
Gabriel Mathne Araujo Silva
📍 Engenharia de Software — UnB / CEUB
💼 GitHub
🔗 LinkedIn

🪪 Licença
Distribuído sob a licença MIT.
Você pode usar, modificar e redistribuir livremente, desde que mantenha os créditos.

yaml
Copiar código
MIT License © 2025 Gabriel Mathne
yaml
Copiar código

---

Deseja que eu adicione também um **badge de linguagem** (ex: `![Python](https://img.shields.io/badge/Py
