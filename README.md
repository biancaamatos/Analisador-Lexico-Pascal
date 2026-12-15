# Analisador Léxico de Pascal

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pascal](https://img.shields.io/badge/Linguagem-Pascal-6D42BA?style=for-the-badge)
![Relatório HTML](https://img.shields.io/badge/Relat%C3%B3rio-HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white)

Primeira etapa de um projeto de compiladores para um subconjunto de Pascal. O analisador percorre o código-fonte caractere por caractere, reconhece os lexemas e atribui um símbolo a cada um deles. A tabela de tokens é a entrada da análise sintática.

## Como funciona

O analisador reconhece palavras reservadas, identificadores, números, strings, operadores e separadores. Comentários e espaços em branco são ignorados. Cada linha da tabela informa a linha do código-fonte, o átomo (texto lido) e o símbolo (categoria do token).

Por exemplo, para a instrução `M := 10;`, são gerados os seguintes tokens.

| Átomo | Símbolo |
| --- | --- |
| `M` | `C_IDENT` |
| `:=` | `C_ATRIBUICAO` |
| `10` | `C_INTEGER` |
| `;` | `C_PONTO_E_VIRGULA` |

Erros léxicos recebem símbolos com o prefixo `C_ERRO`. No programa de exemplo, `123A` gera `C_ERRO_NUMERO_COM_LETRA` porque há uma letra colada ao número.

## Como executar

É necessário ter o Python 3 instalado. O projeto usa apenas a biblioteca padrão.

Com `analisador_lexico.py` e `projeto_automatos.pas` na mesma pasta, abra o terminal nela e execute:

```powershell
python analisador_lexico.py projeto_automatos.pas
```

Para salvar a tabela em CSV e gerar o relatório HTML colorido:

```powershell
python analisador_lexico.py projeto_automatos.pas --csv relatorio-lexico.csv --html relatorio-lexico.html
```

Abra `relatorio-lexico.html` no navegador para ver o total de tokens, a contagem de erros e a tabela com as ocorrências destacadas. O analisador também aceita um arquivo `.txt` com código Pascal no lugar do `.pas`.
