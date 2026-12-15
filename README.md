# Analisador Sintático de Pascal

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pascal](https://img.shields.io/badge/Linguagem-Pascal-6D42BA?style=for-the-badge)
![Relatório HTML](https://img.shields.io/badge/Relat%C3%B3rio-HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)

## Sobre o projeto

Este projeto implementa a segunda etapa de um compilador para um subconjunto de Pascal. O analisador léxico transforma o código-fonte em tokens, e o analisador sintático verifica se esses tokens seguem as regras da gramática.

O parser usa descida recursiva, com rotinas para reconhecer declarações, expressões e comandos. Ao encontrar uma falha, informa a linha, o que esperava e o que apareceu no código. Quando possível, retoma a análise para encontrar outros problemas no mesmo arquivo.

## Gramática coberta

- Estrutura do programa com `PROGRAM`, seção `USES` opcional e bloco `BEGIN ... END`.
- Declarações de constantes, tipos e variáveis, incluindo arrays.
- Funções e procedimentos com parâmetros.
- Atribuições, chamadas de rotinas, expressões aritméticas, lógicas e relacionais.
- Comandos `IF`, `WHILE`, `FOR`, `REPEAT` e `CASE`.

Por exemplo, em `IF M > 5 WRITELN(M)`, o parser indica que esperava `THEN` após a condição.

## Como executar

Com o Python 3 instalado, abra o terminal na pasta que contém `analisador_sintatico.py`, `analisador_lexico.py` e os arquivos `.pas`. O projeto usa a biblioteca padrão do Python.

Para testar um único programa:

```powershell
python analisador_sintatico.py "Teste 1 - Codigo Correto.pas"
```

Para gerar o relatório HTML colorido com todos os testes:

```powershell
python analisador_sintatico.py "*.pas" --html relatorio-sintatico.html
```

Abra `relatorio-sintatico.html` no navegador para ver os totais e os diagnósticos detalhados por arquivo.

## Resultados dos testes

| Arquivo | Tokens | Erros léxicos | Erros sintáticos |
| --- | ---: | ---: | ---: |
| `Teste 1 - Codigo Correto.pas` | 143 | 0 | 0 |
| `Teste 2 - Codigo com Erros de Sintaxe.pas` | 58 | 0 | 8 |
| `Teste 3 - Codigo Grande (Lexico).pas` | 260 | 4 | 3 |
| `Projeto Automatos.pas` | 58 | 1 | 0 |

Os exemplos com erros propositais demonstram como cada etapa sinaliza os problemas. O relatório de referência está em `Analisador Sintatico - Todos os Testes.html`.
