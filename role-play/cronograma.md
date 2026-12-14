# Cronograma por marcos

Os marcos (*milestones*) indicam a ordem do projeto e o que precisa estar pronto para avançar. Você pode estudar o Marco 2 por meses e passar do Marco 3 ao Marco 4 em poucos dias. Cada etapa avança conforme a sua disponibilidade e a conclusão do trabalho.

| Marco | Estado | Entregável e condição de conclusão |
| --- | --- | --- |
| 1 — Contrato de escopo | Ocorrido na história | O Cap. Vilas Boas, pelo CBPMESP, e o Tech Lead da Aurora's Software acordam o objetivo, as etapas do trabalho e a forma de aceite. [Acordo técnico](project-events/marco-01-contrato.md) |
| 2 — Descoberta e requisitos | Planejado | Mapa dos usuários, fluxos, perfis, requisitos e questões em aberto. Cliente e equipe escolhem o primeiro fluxo funcional pela utilidade e pelo escopo, registram critérios de aceitação e priorizam o restante. |
| 3 — Design do produto | Planejado | Pacote de design com tipografia, cores, espaçamentos, biblioteca de componentes de UI no design, fluxos e todas as telas do escopo acordado. Inclui os estados relevantes, acessibilidade e protótipo. Designer, dev e QA revisam juntos o pacote e suas especificações de implementação. |
| 4 — Fundação técnica | Planejado | Primeira build de desenvolvimento reproduzível. O dev consegue clonar o repositório, preparar o ambiente, iniciar o app e rodar a suíte inicial seguindo a documentação. A equipe revisa a configuração, a arquitetura inicial e o fluxo de versionamento. |
| 5 — Primeira entrega funcional | Planejado | O primeiro fluxo escolhido no Marco 2 funciona no app e nas camadas de backend que ele exigir. O dev registra evidências de TDD, QA valida os critérios e a equipe prepara a demonstração. |
| 6 — Demonstração e feedback do Cliente | Planejado | O Cliente vê a entrega funcional e registra o aceite, as pendências e eventuais pedidos de mudança com o PM. |
| 7 — Validação de acessos e entrega para homologação | Planejado | Cliente e equipe confirmam a matriz de acesso. QA verifica todas as combinações de perfil e ação do escopo em ambiente de teste. A equipe entrega a versão homologável, as evidências, as instruções de execução e as pendências registradas. |

Após o Marco 1, a revisão dos documentos prepara o trabalho de repositório, acesso e organização no GitHub. Essas tarefas iniciais podem avançar durante a descoberta. O Designer e o dev podem trabalhar em paralelo nos marcos 3 e 4 conforme as dependências. O Designer mantém a biblioteca visual e o dev implementa os componentes em código à medida que o trabalho exigir. [Plano de fundação](../docs/engineering/foundation-plan.md)

No Marco 4, o dev escolhe com o Tech Lead a arquitetura inicial, configura o projeto React Native e os arquivos do repositório, define os ambientes de desenvolvimento, teste e homologação e combina como o código e as dependências serão versionados. O trabalho inclui instalar as bibliotecas necessárias à base do app, configurar as ferramentas de qualidade e teste e validar a execução local. A fundação pode evoluir quando os fluxos revelarem novas necessidades.

O PM prioriza as issues conforme o objetivo do marco e acompanha o fluxo no quadro do GitHub Projects. Em uma pausa de estudo ou após uma entrega, a equipe pode fazer uma revisão curta do trabalho e uma retrospectiva sobre o que aprendeu. As cadências de Scrum ficam à escolha do participante. O feedback e o aceite do Cliente têm seu próprio marco.

A pasta [project-events](project-events/) registra reuniões e decisões que mudam o estado do projeto. Identifique cada registro pelo marco e, quando houver vários acontecimentos no mesmo marco, pela sua ordem.
