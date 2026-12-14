# NeoCore Computer Lab

Simulador didático interativo de Arquitetura e Organização de Computadores (Von Neumann + princípios RISC), desenvolvido como Prova de Conceito para a disciplina **Computer Architecture and Organization** (UniFECAF).

- **Simulador online:** https://pereradev.github.io/neocore-computer-lab/
- **Vídeo Pitch:** https://youtu.be/azOpZB_izs0
- **Relatório técnico:** [docs/relatorio_tecnico_neocore.pdf](docs/relatorio_tecnico_neocore.pdf)

## Objetivo pedagógico

Permitir que o estudante observe, pulso a pulso de clock, como endereços, instruções, dados e sinais de controle circulam entre CPU, memória e dispositivos de E/S durante a execução de um programa, ligando cada linha de código ao que acontece na máquina.

## Arquitetura simulada

Modelo de Von Neumann: instruções e dados compartilham a mesma memória principal. O ciclo de instrução é dividido em **Busca (Fetch) → Decodificação (Decode) → Execução (Execute)**, com avanço manual ou automático.

### Componentes

| Componente | Função |
|---|---|
| PC | Endereço da próxima instrução |
| MAR | Endereço enviado à memória ou porta de E/S |
| MDR | Buffer de dados e instruções |
| IR | Instrução em execução |
| ACC | Acumulador: operando e resultado |
| UC | Decodifica o opcode e ativa os sinais de controle |
| ULA | `ADD`, `SUB` e `CMP`, com flags `ZERO` e `NEG/CARRY` |
| Cache L1 | 4 linhas, mapeamento direto (`linha = endereço mod 4`), escrita Write-Through |
| RAM | 16 palavras de 16 bits: programa em `0x00`–`0x07`, dados em `0x08`–`0x0F` |
| SSD | Armazenamento não volátil simulado, que guarda a imagem do programa e a carrega para a RAM |

### Barramentos

- **Dados** (bidirecional, 16 bits): instruções e operandos.
- **Endereços** (unidirecional): conteúdo do MAR, da CPU para memória e E/S.
- **Controle:** sinais gerados pela UC (`MEM_READ`, `MEM_WRITE`, `REG_LOAD`, `ALU_OP`, `IO_IN`, `IO_OUT`).

### Conjunto de instruções (16 bits)

Formato fixo, inspirado em RISC: `[4 bits opcode][12 bits operando/endereço]`.

| Opcode | Instrução | Operação |
|---|---|---|
| `0x1` | `IN` | Porta de entrada `0xF0` → ACC |
| `0x2` | `LOAD` | Memória → ACC |
| `0x3` | `ADD` | ACC + memória → ACC |
| `0x4` | `SUB` | ACC − memória → ACC |
| `0x5` | `CMP` | Compara ACC com memória e atualiza as flags |
| `0x6` | `STORE` | ACC → memória |
| `0x7` | `OUT` | ACC → porta de saída `0xF1` |
| `0xF` | `HALT` | Encerra a execução |

### Programas de exemplo

1. **Entrada + Soma + Saída:** lê um valor, soma com a constante 3, grava e exibe o resultado.
2. **Subtração e Comparação:** calcula 10 − 4, compara com 6 (ativa `ZERO`), grava e exibe.

## Como executar

**Online:** acesse https://pereradev.github.io/neocore-computer-lab/

**Localmente:** não há dependências nem etapa de build.

```bash
git clone https://github.com/PereraDev/neocore-computer-lab.git
cd neocore-computer-lab
```

Depois abra `index.html` no navegador.

## Estrutura

```
.
├── index.html               # Simulador (publicado no GitHub Pages)
├── neocore_simulator.html   # Cópia idêntica de index.html
├── docs/
│   └── relatorio_tecnico_neocore.pdf
└── README.md
```

## Autor

**Alex Pereira**
