# Marco 1 — Acordo técnico de escopo e aceite

*Statement of Work (SoW) — versão inicial da contratação fictícia*

| Parte | Representante na reunião |
| --- | --- |
| Corpo de Bombeiros da Polícia Militar do Estado de São Paulo (CBPMESP) | **Cap. Vilas Boas**, representante do Cliente e responsável pelo aceite |
| Aurora’s Software | **Tech Lead**, representante técnico da empresa e responsável pelo compromisso de engenharia |

Na reunião do Marco 1, o Cap. Vilas Boas apresentou a necessidade de uma aplicação mobile. O Tech Lead propôs que a equipe mapeasse as necessidades, projetasse a experiência, preparasse a base técnica e entregasse fluxos demonstráveis com evidências de teste. Os dois acordaram as etapas, as responsabilidades e a forma de avaliar as entregas.

## 1. Objetivo e escopo (*Project Objective & Scope of Work*)

A Aurora’s Software desenvolverá uma aplicação em **React Native** para os usuários e fluxos que o Cliente priorizar durante a descoberta. O trabalho abrange concepção de produto, requisitos, design, arquitetura inicial, ambientes, implementação, verificação, demonstração e entrega para homologação.

O primeiro incremento será um fluxo que permita ao usuário concluir uma tarefa útil. O Cap. Vilas Boas e o PM escolherão o fluxo ao fechar a descoberta, considerando valor, riscos e dependências. O recorte e os critérios aprovados formarão a *Requirements Baseline*, a versão de requisitos que a equipe usará para projetar, implementar e verificar a entrega. A inclusão de novos fluxos segue o processo de mudança de escopo.

React Native é a restrição tecnológica inicial. As demais decisões ficam com a equipe técnica, considerando os requisitos do produto. Na fundação, o dev e o Tech Lead escolhem as ferramentas e bibliotecas necessárias à primeira *build*. Decisões com impacto duradouro ficam registradas em *Architecture Decision Records* (ADRs). Quando houver uma incerteza relevante de viabilidade, a equipe pode antecipar um *Technical Spike*, uma investigação técnica curta com uma pergunta e um resultado esperado.

## 2. Entregáveis e revisões (*Deliverables & Milestone Reviews*)

Os marcos seguem a ordem do [cronograma](../cronograma.md). A revisão de cada marco verifica os entregáveis e as condições de conclusão.

| Marco | Entregáveis e evidências para revisão |
| --- | --- |
| **1 — Contrato de escopo** | Este *Statement of Work* registra as responsabilidades, o ciclo de entrega e a forma de aceite acordados entre Cap. Vilas Boas e Tech Lead. |
| **2 — Descoberta e requisitos** (*Product Discovery & Requirements Baseline*) | PM e Cliente descrevem usuários, tarefas, fluxos, perfis, restrições e prioridades. A equipe documenta requisitos funcionais (*Functional Requirements*) e atributos de qualidade (*Quality Attributes*), seleciona o primeiro fluxo e registra seus *Acceptance Criteria*. Cliente confirma o recorte. Questões em aberto ficam com responsáveis e indicação de qual decisão dependem. |
| **3 — Design do produto** (*Product Design & Design Handoff*) | O Designer entrega fluxos, protótipo, tipografia, *Design Tokens*, biblioteca visual de componentes e especificações de todas as telas do escopo acordado. O pacote inclui navegação, estados relevantes e acessibilidade. Dev e QA revisam viabilidade e condições de teste com o Designer. |
| **4 — Fundação técnica** (*Engineering Foundation*) | O dev conclui a preparação do repositório iniciada após o contrato, define a arquitetura inicial, instala dependências e configura os ambientes e a *Continuous Integration* (CI). O Tech Lead revisa os ADRs e confirma que a equipe consegue obter o código, gerar a *build* e rodar a suíte inicial seguindo o *Setup Guide*. [Plano de fundação](../../docs/engineering/foundation-plan.md) |
| **5 — Primeira entrega funcional** (*First Product Increment*) | O dev implementa o fluxo no app e nas camadas de backend necessárias. A equipe entrega uma *build* identificável, evidências de TDD, cenários de QA e rastreabilidade entre critérios e testes. O incremento fica disponível no ambiente acordado para demonstração. |
| **6 — Demonstração e feedback** (*Product Demo & Customer Acceptance*) | O Cap. Vilas Boas acompanha a demonstração e, com apoio de QA, pode executar cenários de *User Acceptance Testing* (UAT). O PM registra feedback, decisão de aceite, defeitos e pedidos de mudança. |
| **7 — Validação de acessos e entrega para homologação** (*Access Validation & Handover*) | QA verifica todas as combinações de perfil e ação previstas na *Access Control Matrix*, incluindo operações permitidas e bloqueadas. A equipe entrega a versão homologável, *Release Notes*, resultados de verificação, instruções para execução no ambiente acordado e pendências documentadas. |

## 3. Qualidade e método de verificação (*Quality Requirements & Verification*)

**Requisitos mensuráveis.** Durante a descoberta, o Cap. Vilas Boas descreve as condições reais de uso. A equipe converte as condições aplicáveis em requisitos verificáveis, como suporte a dispositivos e versões de sistema, acessibilidade, tempo de resposta e comportamento em redes com limitações. Cada meta de desempenho aprovada inclui métrica, limite, ambiente de referência, método de medição e critério de aprovação. Metas numéricas ficam em aberto até que as condições de uso e o método tenham sido acordados.

**Estratégia e plano de testes.** O Tech Lead e o QA preparam a *Test Strategy* com os tipos de teste e os riscos que cada camada cobre. O *Test Plan* detalha condições, dispositivos ou emuladores, versões, perfis, dados de teste, frequência de execução e evidências a registrar. A equipe define quais verificações rodam a cada mudança em CI e quais são executadas em ambiente de teste antes da revisão de um marco. O QA documenta os passos e resultados esperados em *Test Procedures* para os cenários que exigirem execução controlada.

**Cobertura e rastreabilidade.** Antes do aceite, cada critério do incremento deve ter um cenário de verificação associado e um resultado registrado. A *Requirements Traceability Matrix* (RTM) liga requisito, critério, teste e evidência. Na fundação, dev e Tech Lead definem como medir *Code Coverage*, que partes do código entram no relatório e se será usado algum *Quality Gate*. Um percentual só vira condição de aceite se for acordado com o Cliente e acompanhado da métrica e do escopo de medição.

## 4. Prática obrigatória de TDD (*Test-Driven Development*)

O dev usa TDD para introduzir e modificar comportamentos verificáveis. A equipe esclarece o critério e o dev escolhe a camada adequada, como *Unit Test*, *Component Test* ou *Integration Test*. Para um fluxo que atravesse o sistema, a estratégia também pode incluir um *End-to-End Test* (E2E). Atividades de preparação, como configurar o repositório ou o ambiente, têm verificações próprias de conclusão.

1. **Red.** Escrever um teste para o próximo comportamento e executar para confirmar que a falha tem o motivo esperado.
2. **Green.** Fazer a menor mudança que satisfaça o comportamento e executar o teste novamente.
3. **Refactor.** Melhorar a estrutura se necessário, mantendo o comportamento e repetindo as verificações pertinentes.
4. **Regression Test.** Ao corrigir um defeito reproduzível, capturar o comportamento incorreto em um teste antes da correção sempre que ele puder ser automatizado de forma adequada.

A *Definition of Done* acordada pela equipe inclui código revisado, testes pertinentes passando, critérios rastreáveis e evidências registradas. O dev registra exemplos do ciclo em que observou *Red* e *Green*. O QA verifica a entrega contra os critérios e documenta o que foi executado. O Cliente decide o aceite com base no resultado da entrega.

## 5. Responsabilidades, aceite e mudanças (*Ownership, Acceptance & Change Control*)

- **Cap. Vilas Boas, Cliente.** Confirma usuários, prioridades e regras de negócio. Valida a matriz de acessos com a equipe e decide o aceite das entregas submetidas.
- **PM.** Conduz a descoberta, mantém o *Product Backlog* no GitHub Issues e acompanha o fluxo de trabalho no GitHub Projects. Coordena os marcos e registra decisões. Revisões curtas de progresso e aprendizado podem acontecer conforme o trabalho avançar.
- **Tech Lead.** Responde pelas decisões técnicas da Aurora’s Software, orienta o dev, revisa arquitetura e testes e explica os termos de engenharia em inglês durante as aulas da simulação.
- **Product Designer.** Define a experiência, prepara o *Design Handoff* e esclarece o comportamento dos componentes e das telas.
- **Dev.** Prepara a base técnica, implementa os fluxos, escreve os testes e apresenta evidências das decisões e verificações.
- **QA.** Prepara e executa cenários, registra evidências e defeitos e apoia o Cliente durante a homologação.

O PM registra a decisão do Cliente como **aceito**, **aceito com pendências acordadas** ou **devolvido para correção**. O registro identifica a *build*, os critérios verificados e o encaminhamento de cada pendência. Se um pedido mudar o escopo aprovado, o PM abre um *Change Request*. A equipe avalia o impacto em design, arquitetura, testes e marcos. O Cliente aprova a mudança antes de ela entrar na versão acordada dos requisitos.

## Encaminhamento da reunião

O Cap. Vilas Boas e o Tech Lead confirmaram o acordo de escopo e encaminharam o trabalho ao PM para abrir a descoberta. A primeira aula prepara o dev para essa conversa. O Tech Lead apresenta os termos do acordo, explica como um requisito se torna verificável e conduz um exercício curto de *Red–Green–Refactor*. O dev escolhe o teste e escreve o código quando chegar a hora de implementar. [Aula de abertura](../../lessons/primeira-aula.md)
