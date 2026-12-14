# Plano de fundação técnica (*Engineering Foundation Plan*)

A preparação começa após o Marco 1 e termina com a *build* reproduzível do Marco 4. A parte de repositório e organização pode avançar enquanto a equipe descobre o produto. A arquitetura e as bibliotecas do app são decididas conforme os requisitos se tornam claros.

| Etapa | Trabalho | Evidência de conclusão |
| --- | --- | --- |
| **Revisão dos documentos** (*Documentation Review*) | Alinhar acordo, marcos, papéis, aulas e fluxo de trabalho. | O guia aponta para os documentos vigentes. A equipe concorda sobre onde encontrar decisões, lições e tickets. |
| **Preparação do repositório** (*Repository Bootstrap*) | Definir repositório, visibilidade e responsável administrativo. Adotar `main` e branches curtas de trabalho. Combinar o uso de PRs e a proteção da branch principal. | Um PR de preparação percorre o fluxo acordado. As regras correspondem aos acessos disponíveis. |
| **Acesso dos agentes** (*Access Model*) | Identificar qual conta ou integração vai atuar no GitHub. Decidir quais ações precisam ser autorizadas, como ler o projeto, abrir issues e comentar. Definir quem administra o repositório e quem pode fazer merge. | Verificar em itens de teste as operações autorizadas e registrar quais ações cabem ao participante. |
| **Acompanhamento do trabalho** (*Work Tracking Setup*) | Criar o quadro do GitHub Projects com estados `Backlog → Ready → In Progress → In Review → Done` e um campo de marco. Usar GitHub Issues para *Engineering Tasks*, *User Stories* e *Bug Reports*, com título, objetivo, critério de conclusão e marco. | Uma issue de preparação aparece no quadro, tem critérios claros e pode ser vinculada ao PR correspondente. |
| **Base do app** (*Application Foundation*) | Definir arquitetura inicial, configuração do React Native, ambientes e dependências da primeira build. Preparar o guia de setup, a suíte inicial e as verificações de CI. Registrar decisões duradouras em ADRs conforme surgirem. | Em um checkout limpo, o dev consegue seguir o guia, executar os testes e gerar a build. A CI roda as verificações acordadas no PR. |

O participante revisará os acessos na etapa seguinte. As tarefas desta tabela formam o plano de preparação. Conforme o GitHub estiver disponível, registre as tarefas executáveis como issues e acompanhe seu andamento no quadro.

Uma issue técnica fica pronta quando o resultado esperado pode ser verificado. Uma issue funcional fica pronta quando o comportamento a implementar tem critérios observáveis. Durante a revisão de uma entrega funcional, use os resultados de teste e o PR para discutir as decisões de TDD.
