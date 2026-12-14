# Aula 1 — Do contrato ao primeiro teste

Esta aula liga um acordo de escopo ao primeiro teste que o dev pode escrever. Para usar a aula na abertura da simulação, consulte o [contrato de escopo](../role-play/project-events/marco-01-contrato.md) e o [cronograma](../role-play/cronograma.md). Use os termos que ajudarem na conversa e registre as dúvidas na memória do Tech Lead.

## Da indústria para software

| Prática conhecida | Termo em inglês | Como aparece no projeto |
| --- | --- | --- |
| Limites do trabalho contratado | *Scope of Work* | A descoberta vai definir o primeiro recorte. Novos fluxos exigem uma decisão de escopo e prioridade. |
| Marco de projeto e item entregue | *Milestone* e *Deliverable* | O Marco 4 é o momento em que a equipe confirma a fundação técnica. Uma build de desenvolvimento reproduzível é seu entregável verificável. |
| Requisito e condição de aprovação | *Requirement* e *Acceptance Criterion* | O requisito descreve uma necessidade. O critério descreve uma condição observável para aceitar a entrega. O plural é *Acceptance Criteria*. |
| Método de teste e equipamento | *Test Procedure*, *Test Environment* e *Test Tools* | QA registra precondições, passos e resultados esperados. Quando afeta o resultado, inclui o aparelho ou emulador, a versão do sistema, a versão do app e as contas de teste. |
| Plano de controle | *Test Strategy*, *Test Plan* e *Test Execution Schedule* | A estratégia define a abordagem. O plano detalha o escopo e os recursos de validação. A programação de execução indica o que roda a cada mudança e o que roda antes de um marco, conforme o projeto exigir. Em automação, esses gatilhos podem ser configurados no *CI pipeline*. |
| Desenho técnico acordado | *Specification*, *Design Specification* ou *Interface Specification* | O documento depende da decisão. Um protótipo pode orientar a interface. O contrato da API (*API Contract*) descreve como app e servidor se comunicam. Um acordo sobre o comportamento pode ficar na especificação funcional e nos critérios. |
| Limite ou meta de qualidade | *Quality Target* ou *Performance Threshold* | Se houver requisito mensurável, a equipe acorda a métrica, o limite e o método de medição. Como exemplo didático, pode medir a latência do login em um ambiente definido. Para discutir qualidade estatística, use *Process Capability* ou *Sigma Level* quando a medida e o método corresponderem a esses conceitos. |
| Relação entre requisito e verificação | *Requirements Traceability* | Vincule cada cenário de teste a um critério de aceitação e registre a evidência para a revisão. |
| Revisão com o cliente e melhoria interna | *Customer Acceptance*, *Sprint Review* e *Sprint Retrospective* | O Cliente decide o aceite da entrega acordada. Na *Sprint Review*, equipe e interessados inspecionam o incremento e discutem adaptações. Na retrospectiva, a equipe avalia como trabalhou. |

## Quando começar o TDD

“Comportamento suficientemente entendido” é uma expressão descritiva. Na prática, tente escrever um *testable acceptance criterion*, um critério que permita distinguir o resultado esperado do inesperado. *Definition of Ready* é o nome que algumas equipes dão a um acordo de prontidão para iniciar um item. Se a equipe usar esse acordo, ele se aplica ao item de trabalho. Você pode identificar um comportamento testável mesmo quando ainda há dúvidas sobre outras partes da entrega.

Use um exemplo didático de login. Em uma conta de teste, **Given** uma conta habilitada, **When** a pessoa envia dados de acesso válidos, **Then** o app abre a área autenticada. *Given / When / Then* organiza as precondições, a ação e o resultado. Os critérios do primeiro fluxo do projeto virão da descoberta.

Peça ao dev para escolher qual parte desse exemplo quer observar primeiro e explicar por quê. Se ele escolher a mudança de tela, pode simular uma resposta de sucesso em um *component test*. Se quiser verificar o comportamento do servidor diante de uma conta válida, pode começar com um *integration test*. Pergunte o que cada escolha prova e que comportamento ainda precisaria ser verificado.

No ciclo *Red–Green–Refactor*, o dev escreve o teste e vê a falha pelo motivo esperado (*Red*), faz a menor mudança para o teste passar (*Green*) e melhora a estrutura mantendo os testes passando (*Refactor*). Depois escolhe o próximo comportamento com base no que ainda falta para cumprir o critério. A validação de QA e o aceite do Cliente usam as evidências da entrega conforme o escopo acordado.
