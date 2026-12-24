---
name: consultar-codigos
description: Localiza código CID-10 e procedimento do SUS (SIGTAP), com nome oficial em português, valor de referência, limite de idade e CID aceitos. Use quando a pessoa pedir CID para atestado, laudo, relatório, guia ou solicitação de exame, o significado de um código CID, código de procedimento, AIH, APAC ou valor na tabela do SUS.
---

# Consultar códigos

1. Doença ou código CID: `lookup_codes` com o nome em português ou o código.
2. Procedimento: `lookup_codes` com `system: "sigtap"`. Para saber quais procedimentos aceitam um CID, acrescente `icd10`.
3. Sem resultado, tente o nome técnico: a tabela usa a grafia da CID-10, como «Diabetes mellitus não-insulino-dependente» para o tipo 2.
4. Mostre o código, o nome oficial e o mês da tabela. Havendo subcategoria mais específica, liste as opções para a pessoa escolher.

## Cuidados

- O diagnóstico é de quem atende. Não deduza o CID de uma lista de sintomas.
- O valor é a referência federal; o estado ou o município pode complementar.
- CID em atestado depende de autorização do paciente.
