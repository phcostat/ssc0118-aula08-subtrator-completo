# Aula 08 — Subtrator de palavras de 4 bits

Projeto prático da disciplina **SSC0118 — Sistemas Digitais** (ICMC-USP), desenvolvido no Intel Quartus Prime para a placa DE0-CV (Cyclone V 5CEBA4F23C7).

## O que o circuito faz

Subtrator de duas palavras de 4 bits em cascata (ripple-borrow), encadeando subtratores completos da Aula 07 e exibindo entradas e resultado em displays de 7 segmentos (bloco da Aula 04).

## Arquivos

- `aula04.bdf`
- `aula04.bsf`
- `aula07.bdf`
- `aula07.bsf`
- `aula08.bdf`
- `aula08.qpf`
- `aula08.qsf`
- `relatorio.txt`
- `README.md` — este arquivo
- `.gitignore` — ignora arquivos gerados pelo Quartus

O relatório completo da aula, com objetivo, lógica utilizada e mapeamento de pinos, está em [`relatorio.txt`](relatorio.txt).

## Como abrir

Abra o arquivo `.qpf` no Quartus Prime, compile o projeto e grave na placa DE0-CV. Os arquivos gerados de compilação (`db/`, `output_files/` etc.) não são versionados.

## Autor

Pedro Henrique Costa Teixeira — graduando em Ciências de Computação no ICMC-USP.
