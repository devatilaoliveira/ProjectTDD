# Code Coverage, Requirements Coverage e Test Evidence

**Code Coverage** mede o que a suíte executou. *Line Coverage* conta linhas executadas. *Branch Coverage* acompanha caminhos de decisão, como os resultados verdadeiro e falso de uma condição. Escolha a métrica de acordo com o que quer observar.

**Requirements Coverage** mede quais requisitos estão associados a verificações. Uma matriz de rastreabilidade (*Requirements Traceability Matrix*) pode ligar cada requisito ao cenário que o verifica, ao resultado da execução e à evidência.

**Test Evidence** é o registro do que foi executado e observado. Para um teste automatizado, pode ser o relatório de execução associado à revisão do código. Para um procedimento manual, registre versão, ambiente, passos e resultados conforme a relevância para repetir o teste.

## Exercício

Uma loja fictícia oferece frete grátis a partir de R$ 100,00, inclusive. Proponha testes para R$ 99,99, R$ 100,00 e R$ 100,01. Qual cenário prova que o limite é inclusivo? Um teste abaixo e outro acima do limite podem executar os dois caminhos da decisão. O caso exatamente no limite é o que distingue os comportamentos de `>` e `>=`.

Pratique os termos em inglês descrevendo o exemplo. Identifique o *requirement*, escreva um *acceptance criterion* e explique o que seria uma evidência de teste suficiente.
