# Visão da Demanda (VD)

## Projeto: Portal da DRI Unificado de Oportunidades e Mobilidade Internacional

**Instituição:** Universidade de Fortaleza (Unifor)  
**Disciplina / Contexto:** T193-16 — Requisitos e Modelagem de Sistemas  
**Metodologia de Desenvolvimento:** Scrum  
**Referência de implementação analisada:** versão navegável atual do `index.html` (arquivo de trabalho `index-preliminar-atualizado-v5.html`).

---

## Histórico de Versões

| Data | Versão | Descrição | Autor |
|---|---:|---|---|
| 29/10/2026 | 1.0 | Criação inicial da visão da demanda do PUMI. | Equipe 3 — Nicholas |
| 01/11/2026 | 1.1 | Revisão da visão, consolidação das frentes de Gestão de Oportunidades e Portal de Internacionalização e delimitação para MVP Scrum. | Equipe 3 |
| 10/11/2026 | 1.2 | Ajuste de perfis de acesso, funcionalidades, diagramas e histórias de usuário. | Equipe 3 |
| 23/11/2026 | 2.0 | **Revisão pós-entrevista com Stakeholder (DRI):** adequação à governança do Marketing, conformidade estrita com LGPD e regras de imigração/frequência (75%), integração ao ecossistema Unifor (sem site externo), inclusão de mobilidade docente/*web impact*, quiz interativo de destinos e guia de contexto local em Fortaleza. | Equipe 3 |
| 03/12/2026 | 3.0 | **Compatibilização com o protótipo navegável:** descrição dos fluxos, telas, perfis e funcionalidades efetivamente implementados no `index.html`, com separação explícita entre recursos demonstrativos, requisitos parcialmente atendidos e integrações ainda previstas. | Equipe 3 |

> **Nota de elaboração:** Esta versão preserva o Objetivo, a Proposta de Valor e as Partes Interessadas da visão original, atualizando a descrição funcional para refletir o navegável existente. As informações de oportunidades, convênios, notícias, métricas, prazos, depoimentos e publicações utilizadas no protótipo são demonstrativas e precisam ser validadas pela DRI antes de qualquer publicação institucional. O protótipo não representa, por si só, uma implantação no portal oficial da Unifor.

---
## 1. Objetivo

Definir a visão, a proposta de valor, o escopo e os requisitos do **Portal da DRI Unificado de Oportunidades e Mobilidade Internacional**, concebido como um **módulo de expansão integrado ao ambiente digital oficial da Unifor e da Diretoria de Relações Internacionais (DRI)** — e não como um site externo separado.

O papel do sistema é **centralizar orientações práticas, facilitar a descoberta de destinos e oportunidades acadêmicas (discentes e docentes), impulsionar a visibilidade científica internacional (*web impact*) e organizar o contato inicial com a DRI**, respeitando rigorosamente as diretrizes visuais e editoriais do **Departamento de Marketing**, a **Lei Geral de Proteção de Dados (LGPD)** e as normas legais de imigração e ensino superior.

---

## 2. Proposta de Valor

### 2.1. Visão

Ser a extensão digital oficial, confiável e integrada da internacionalização da Unifor: um ambiente orientativo onde estudantes da instituição, docentes e candidatos estrangeiros encontrem caminhos claros para **estudar e pesquisar no exterior**, **vivenciar a Unifor em Fortaleza** e **fortalecer o impacto internacional (*web impact*) da Universidade**.

### 2.2. Proposta de Valor para a DRI e para a Instituição

O PUMI estrutura-se em três frentes estratégicas alinhadas à atuação real da DRI:

1. **Descoberta Inteligente e Apoio à Decisão (Mobilidade de Saída):** organiza editais (próprios e de parceiros como Santander), prazos com antecedência necessária para trâmites consulares e um **Quiz/Assistente Interativo de Afinidade**, permitindo comparar países, cidades, custo de manutenção, cultura e prós/contras.
2. **Acolhimento e Contexto Local (Mobilidade de Entrada):** oferece ao estudante estrangeiro um manual prático sobre disciplinas ofertadas em inglês/outros idiomas, bairros, moradia, custo de vida e localização estratégica da Unifor em Fortaleza (proximidade com praias, shoppings, bancos e comércio).
3. **Visibilidade Acadêmica e Mobilidade Docente (*Web Impact*):** cria uma vitrine institucional para cooperação e intercâmbio de professores, apoiando a divulgação e o monitoramento de oportunidades de publicação científica internacional em periódicos qualificados e sem custos proibitivos.

**Valor entregue à DRI e à Unifor:**
* **Redução do atendimento repetitivo ("boca a boca" e e-mails básicos):** centralização de orientações de pré-chegada, moradia, documentação, custos e funcionamento acadêmico.
* **Mitigação de riscos legais e acadêmicos:** alertas claros sobre a obrigatoriedade do **visto de estudante** (evitando tentativas de matrícula apenas com passaporte/turismo e penalidades junto à Polícia Federal e MEC) e sobre a regra inegociável de **75% de frequência mínima**.
* **Conformidade com a governança institucional:** fluxo administrativo desenhado para que a DRI prepare conteúdos e submeta ao crivo visual, textual e de imagem do Departamento de Marketing.
* **Projeção internacional com privacidade:** divulgação de métricas agregadas de mobilidade e produção científica internacional sem expor dados pessoais de alunos (LGPD).

---

## 3. Descrição da Demanda

A demanda permanece sendo a criação de uma aplicação web responsiva para centralizar as jornadas de internacionalização da Unifor, apoiar a descoberta de oportunidades, orientar estudantes e docentes e organizar o relacionamento inicial com a DRI. A solução-alvo continua concebida como módulo integrado ao ambiente digital oficial da Unifor.

Para validar essa visão, o projeto dispõe de um **protótipo web navegável em arquivo HTML único (`index.html`)**, com navegação entre páginas, formulários, filtros, simuladores, mapas e áreas restritas por perfil. Essa versão demonstra a experiência e os fluxos principais, mas ainda funciona de maneira independente do portal institucional: não possui banco de dados, serviço de autenticação institucional, integração com sistemas acadêmicos ou publicação real em servidor.

### 3.1. Públicos e Jornadas Principais

* **Estudantes da Unifor — mobilidade de saída:** na página inicial, acessam a jornada de estudante; consultam oportunidades, instituições conveniadas, mapa e detalhes de editais; utilizam o quiz e o comparador de destinos; simulam elegibilidade; consultam o Guia de Mobilidade de Saída; registram interesse em oportunidades e acompanham os registros em **Minha DRI**. Também podem iniciar a manifestação para a chamada demonstrativa de Intercâmbio Semestral 2027.1.
* **Estudantes estrangeiros — mobilidade de entrada:** acessam a jornada *International Student* e o **Arrival Guide**, apresentado em inglês. O guia reúne orientações de candidatura e chegada, visto de estudante, frequência mínima de 75%, consulta demonstrativa de disciplinas por idioma, área e semestre, planejamento de moradia e custos em Fortaleza e canais de contato com a DRI. O código atual não contém um formulário próprio de candidatura Incoming; o direcionamento é feito por instruções e canais oficiais.
* **Docentes da Unifor — mobilidade e pesquisa internacional:** consultam a página Pesquisa e Docência, oportunidades dirigidas ao público docente e uma vitrine demonstrativa de publicações científicas internacionais. No painel **Minha DRI DOCENTE**, acompanham interesses registrados e submetem artigos ou trabalhos para curadoria editorial do Marketing.
* **Diretoria de Relações Internacionais (DRI):** utiliza um painel restrito para acompanhar interesses e inscrições demonstrativas, consultar e atualizar indicadores agregados da sessão, elaborar esboços de notícias, encaminhá-los ao Marketing e consultar o histórico de ações.
* **Departamento de Marketing:** utiliza painel restrito para revisar conteúdos submetidos pela DRI, aprovar ou devolver esboços para ajustes, validar submissões científicas de docentes, cadastrar/editar convênios e seus guias, e publicar notícias demonstrativas.
* **Visitantes e parceiros:** navegam pelo conteúdo público, consultam oportunidades, instituições, mapa, guias, histórias, metas e informações institucionais, sem necessidade de autenticação para essas consultas.

### 3.2. Organização da Navegação e das Telas

A navegação superior do protótipo é composta por **Início**, **Oportunidades**, **Quiz de destinos**, **Guias**, **Pesquisa e Docência** e **Sobre a DRI**, além do acesso direto ao **Arrival Guide** em inglês. O botão de conta muda conforme o perfil autenticado e conduz à área correspondente.

Alguns elementos previstos como áreas conceituais independentes na visão são apresentados como subseções de páginas existentes, e não como páginas autônomas:

| Área conceitual | Como aparece no navegável |
|---|---|
| **Início** | Página inicial com apresentação institucional, três jornadas (Estudante Unifor, International Student e Pesquisa e Docência), histórias de estudantes, até três oportunidades mais recentes, chamadas para o quiz e guia de saída, seis notícias demonstrativas em “Acontece na DRI” e metas quantitativas agregadas. |
| **Oportunidades** | Catálogo pesquisável com filtros por público, modalidade, situação e prazo; ordenação por prazo ou ordem alfabética; comparação de até três oportunidades; acesso aos detalhes, guias institucionais e mapa. |
| **Elegibilidade** | Aba “Simulador de elegibilidade” dentro de Oportunidades. O usuário informa vínculo acadêmico, curso, PMG, idioma, percentual do curso concluído, passaporte e situação de reprovações; o resultado lista opções compatíveis ou os critérios não atendidos. |
| **Instituições** | Aba “Mapa de Convênios”, dentro de Oportunidades, com mapa-múndi, seleção por regiões, zoom, pontos das instituições, ficha resumida e acesso ao guia da instituição. Também há catálogo por continente. |
| **Janelas** | Chamada destacada de **Intercâmbio Semestral 2027.1**, apresentada na página inicial e no catálogo de Oportunidades. O botão “Inscrever-se” abre um fluxo em três etapas: seleção de curso e vaga compatível, preenchimento de matrícula/nome/e-mail institucional e confirmação com protocolo demonstrativo. |
| **Histórias** | Seção “Histórias que inspiram” na página inicial, com quatro depoimentos demonstrativos/reproduzidos da área de alunos do site original da DRI. Não existe, nesta versão, um formulário para cadastrar novos depoimentos. |
| **Dúvidas e contato** | Não há uma página independente de FAQ. As informações de contato, setores e canais de atendimento aparecem em “Sobre a DRI”, nos guias e em avisos contextuais. |

### 3.3. Módulos do Produto e Implementação no Protótipo

| Módulo | Finalidade | Recursos demonstrados no `index.html` | Situação no navegável |
|---|---|---|---|
| **Portal e jornadas da DRI** | Apresentar as frentes de internacionalização e orientar cada público. | Página inicial com jornadas para estudante da Unifor, estudante internacional e docente; navegação principal, notícias e metas. | Implementado como experiência demonstrativa. A integração ao portal institucional ainda não existe. |
| **Quiz e comparador de destinos** | Apoiar a escolha de destinos antes da candidatura. | Quiz de quatro etapas (idioma, orçamento, cultura e objetivo); apresentação de destinos ilustrativos; comparação de oportunidades selecionadas, limitada a três itens. | Implementado com dados de demonstração; as sugestões não constituem recomendação oficial nem garantem vaga. |
| **Catálogo de oportunidades** | Centralizar oportunidades discentes, incoming e docentes. | Busca textual, filtros por público/modalidade/situação/prazo, ordenação e página de detalhes com instituição, destino, idioma, áreas, moradia, custos e links oficiais. | Implementado com registros demonstrativos sujeitos à validação da DRI. |
| **Mapa e catálogo de instituições** | Facilitar a descoberta geográfica das instituições conveniadas. | Mapa-múndi interativo, pontos das instituições, navegação por regiões, zoom, detalhes e catálogo por continente. | Implementado; convênios, coordenadas e URLs precisam de validação institucional. |
| **Simulador de elegibilidade** | Oferecer uma verificação preliminar de compatibilidade. | Formulário orientativo com PMG, curso, vínculo, idioma, percentual concluído, passaporte e reprovações; comparação com os critérios cadastrados para instituições. | Implementado como simulação local, sem consulta a histórico acadêmico ou validação documental. |
| **Guias de mobilidade e alertas** | Reduzir dúvidas e prevenir falhas de preparação. | Guia de saída em português e Arrival Guide em inglês; instruções de candidatura, documentos, visto, frequência, cursos, moradia, custos e contato. | Implementado em conteúdo demonstrativo. Informações legais, acadêmicas e prazos devem ser confirmados pela DRI. |
| **Janela de intercâmbio semestral** | Simular o recebimento de manifestações de candidatura a uma chamada. | Seleção de curso, filtragem de vagas compatíveis, escolha de instituição, formulário com matrícula/nome/e-mail e geração de protocolo demonstrativo. | Implementado para a chamada ilustrativa 2027.1. |
| **Minha DRI — estudante** | Permitir acompanhamento individual dos registros. | Lista de interesses e inscrições semestrais, situação, histórico/linha do tempo, orientações recebidas e possibilidade de cancelar um interesse. | Implementado apenas durante a sessão atual. |
| **Pesquisa e Docência** | Dar visibilidade à cooperação e à produção científica. | Página de publicações com filtro por área, detalhes/abstract/citação e links; oportunidades docentes; painel para submissão de publicação por URL ou PDF. | Implementado em caráter demonstrativo. Métricas e registros científicos precisam de conferência e autorização. |
| **Minha DRI DOCENTE** | Apoiar o acompanhamento do docente. | Consulta aos interesses registrados pelo docente e acompanhamento das submissões científicas e do status de revisão. | Implementado durante a sessão atual. |
| **Gestão DRI** | Organizar atendimento e preparação de conteúdo. | Abas de Interesses, Esboços, Indicadores e Histórico; seleção e acompanhamento de registros; alteração de situação; mensagens/orientações internas; edição de indicadores; criação e envio de esboços ao Marketing. | Implementado parcialmente como painel demonstrativo e sem comunicação externa real. |
| **Painel Marketing** | Aplicar governança editorial e manter convênios. | Fila de revisão com checklist; aprovação ou solicitação de ajustes; revisão de publicações docentes; cadastro/edição de convênios e guias; URLs de mapa; publicação direta de notícias; histórico. | Implementado em memória de sessão; não efetiva publicação no portal institucional. |
| **Privacidade e acessibilidade** | Explicitar limites de dados e apoiar leitura. | Página de privacidade, ausência de envio para servidor, controles de alto contraste e tamanho de fonte, além de link para pular ao conteúdo principal. | Implementado no protótipo; requisitos completos de acessibilidade e LGPD ainda dependem de avaliação institucional. |

### 3.4. Diretrizes de Experiência, Governança e Conformidade

* **Integração institucional como objetivo:** a visão-alvo continua sendo um módulo integrado ao ambiente oficial da Unifor. O protótipo atual é um arquivo web independente e não deve ser descrito como integração já concluída.
* **Governança de publicação:** a DRI prepara esboços de notícias e os encaminha ao Marketing. O Marketing revisa os itens com checklist, aprova ou devolve para ajustes. O painel também permite cadastrar convênios e publicar notícias demonstrativas. Essa operação altera apenas o estado do protótipo.
* **Privacidade e LGPD:** a área pública apresenta métricas agregadas e não exibe dados individuais de estudantes. Dados pessoais inseridos nos formulários aparecem apenas nas áreas restritas de demonstração e não são enviados a servidores.
* **Dados somente em memória:** interesses, inscrições, mensagens, esboços, convênios criados, notícias e alterações de métricas permanecem no estado da aplicação durante a sessão. Ao recarregar ou encerrar a página, o estado volta aos dados iniciais. Não há persistência em banco de dados ou armazenamento local para manter as operações.
* **Autenticação simulada:** os perfis e o acesso às áreas restritas são demonstrados por credenciais/perfis de teste definidos no código. Não existe integração com SSO, diretório institucional ou sistema de matrícula.
* **Conteúdo de demonstração:** oportunidades, datas, vagas, critérios de elegibilidade, indicadores, artigos e notícias não devem ser tratados como dados oficiais sem validação da DRI e das áreas responsáveis.
* **Regras acadêmicas e migratórias:** o simulador e os guias são orientativos. A confirmação de visto, frequência, elegibilidade, documentação, aproveitamento de disciplinas e candidatura permanece sob os processos oficiais da Unifor e das instituições parceiras.
* **Idioma:** a página Arrival Guide apresenta conteúdo em inglês e os recursos de chegada prioritários. A interface administrativa e a maior parte do conteúdo do protótipo permanecem em português; não há tradução automática ou gestão completa de versões multilíngues.

### 3.5. Limites Identificados na Comparação com a Visão Original

A análise do código identificou itens da visão original que não estão integralmente representados no navegável atual:

1. **Integração com o portal oficial e SSO:** não implementada; o HTML é executado de forma independente e usa autenticação simulada.
2. **Persistência e integração de dados:** não implementadas; não há backend, banco de dados, integração acadêmica, API de oportunidades ou envio real de mensagens/e-mails.
3. **Candidatura Incoming:** o Arrival Guide orienta o estudante estrangeiro e direciona aos canais oficiais, mas não existe formulário próprio de candidatura/nomeação Incoming.
4. **FAQ dedicado:** não há página específica de perguntas frequentes; dúvidas são encaminhadas para guias e informações de contato da DRI.
5. **Histórias de estrangeiros e bolsas:** a página inicial contém quatro depoimentos de estudantes da Unifor. Não há, nesta versão, depoimentos próprios de estudantes estrangeiros recebidos, relato específico sobre Buddy Program ou história dedicada a bolsas de mobilidade.
6. **Tradução estratégica:** o Arrival Guide está em inglês, mas não existe fluxo funcional para criar, revisar e manter versões traduzidas de todos os conteúdos.
7. **Indicadores oficiais:** os números exibidos são metas ou valores ilustrativos editáveis no painel DRI, não métricas conectadas a uma base institucional verificada.

Esses pontos devem permanecer registrados como requisitos de evolução ou validação, e não como funcionalidades já concluídas.

---

## 4. Partes Interessadas

As partes interessadas definidas na versão original são mantidas. A coluna de implementação explicita como cada grupo aparece no protótipo, sem alterar seu papel institucional.

| Parte Interessada | Papel no Projeto | Necessidades e Responsabilidades originais | Relação com o navegável atual |
|---|---|---|---|
| **Diretoria de Relações Internacionais (DRI)** | Stakeholder principal e área de negócio | Definir regras de mobilidade discente e docente; elaborar rascunhos de editais, guias e comparativos; acompanhar manifestações de interesse; consolidar indicadores agregados. | Perfil de Gestor DRI com painel de interesses/inscrições, indicadores, esboços de notícias e histórico. A gestão é demonstrativa e restrita à sessão. |
| **Departamento de Marketing (Unifor)** | Stakeholder de governança e aprovação | Validar identidade visual, qualidade textual, imagens e riscos institucionais; aprovar e efetivar a publicação de conteúdos no ecossistema oficial da Unifor. | Perfil de Marketing com fila de revisão, checklist, devolução para ajustes, publicação demonstrativa de notícias, curadoria de submissões científicas e manutenção de convênios. Não publica no portal real. |
| **Estudantes da Unifor** | Usuários finais (Mobilidade de Saída) | Descobrir destinos compatíveis (via quiz e comparativos), entender custos, prazos consulares e requisitos acadêmicos, verificar elegibilidade e registrar interesse. | Jornada de estudante, catálogo, quiz, comparador, simulador, guia de saída, janela de intercâmbio e painel Minha DRI. |
| **Estudantes Estrangeiros** | Usuários finais (Mobilidade de Entrada) | Consultar conteúdos essenciais em inglês sobre visto de estudante, disciplinas em outros idiomas, frequência de 75% e vida em Fortaleza (moradia e proximidades). | Jornada International Student e Arrival Guide em inglês, com regras, etapas, filtros demonstrativos de disciplinas, orientações sobre Fortaleza e contato. A candidatura Incoming não é submetida pelo protótipo. |
| **Docentes da Unifor** | Usuários finais (Cooperação e Pesquisa) | Acessar oportunidades de intercâmbio docente, parcerias internacionais e informações sobre periódicos científicos para elevar o *web impact* institucional. | Página Pesquisa e Docência, oportunidades com público docente, Minha DRI DOCENTE e formulário de submissão de publicações para curadoria. |
| **Equipe de TI / Infraestrutura Unifor** | Stakeholder técnico | Orientar integração com o portal institucional, hospedagem, autenticação (SSO), segurança e conformidade LGPD. | A integração técnica ainda não está implementada. A equipe de TI permanece responsável por avaliar hospedagem, SSO, backend, proteção de dados e integração ao ambiente institucional em uma etapa futura. |
| **Equipe de Desenvolvimento (Equipe 3)** | Equipe de projeto | Levantar e modelar requisitos, priorizar backlog, desenvolver o MVP alinhado às restrições institucionais e validar incrementos. | Responsável pelo protótipo HTML/JavaScript, navegação entre jornadas, fluxos interativos, painéis demonstrativos e compatibilização deste documento com o código. |

---

## 5. Personas

### 5.1. Lucas — Estudante da Unifor (Mobilidade de Saída)
* **Descrição:** Estudante de graduação interessado em intercâmbio, mas indeciso sobre qual país escolher e desinformado sobre custos de manutenção e trâmites consulares.
* **Objetivos:** Descobrir destinos alinhados ao seu perfil, comparar custo de vida e cultura, verificar elegibilidade preliminar e organizar prazos com antecedência.
* **Dores:** Dúvida entre países; confusão entre passaporte e visto de estudante; desconhecimento sobre prazos de envio de documentos a consulados.
* **Necessidades no PUMI:** Quiz interativo de afinidade, fichas comparativas de destinos, alertas de vistos/prazos e verificador preliminar de elegibilidade.

### 5.2. Claire — Estudante Estrangeira (Mobilidade de Entrada)
* **Descrição:** Universitária estrangeira que deseja realizar mobilidade acadêmica na Unifor em Fortaleza.
* **Objetivos:** Entender em inglês como funciona a candidatura, quais disciplinas são ofertadas fora do português, onde morar perto do campus e quais regras acadêmicas e migratórias precisa cumprir.
* **Dores:** Falta de informações práticas sobre bairros, moradia e entorno da Unifor; risco de viajar sem o visto de estudante adequado ou estranhar a exigência de 75% de frequência.
* **Necessidades no PUMI:** Manual do estrangeiro em inglês, guia de localização/moradia em Fortaleza e alertas claros sobre visto obrigatório e 75% de frequência.

### 5.3. Camila — Profissional da DRI
* **Descrição:** Analista da DRI que atende dúvidas de alunos e docentes, organiza editais e prepara comunicações institucionais.
* **Objetivos:** Reduzir o volume de e-mails repetitivos sobre dúvidas básicas, manter minutas de editais e guias organizadas e submeter atualizações ao Marketing com agilidade.
* **Dores:** Retrabalho respondendo às mesmas perguntas sobre moradia, vistos e prazos; necessidade de alinhar publicações ao fluxo de aprovação do Marketing sem expor dados pessoais (LGPD).
* **Necessidades no PUMI:** Ambiente de gestão de rascunhos com fluxo de aprovação para o Marketing, centralização de guias FAQ e painel de manifestações de interesse.

### 5.4. Prof. Roberto — Docente da Unifor
* **Descrição:** Professor pesquisador interessado em cooperação internacional, intercâmbio docente e publicação de artigos no exterior.
* **Objetivos:** Encontrar oportunidades de mobilidade para docentes e identificar periódicos científicos internacionais qualificados sem custos proibitivos.
* **Dores:** Falta de visibilidade centralizada sobre ações voltadas a docentes e dificuldade para mapear revistas recomendadas que contribuam para o *web impact* da Unifor.
* **Necessidades no PUMI:** Vitrine dedicada à mobilidade docente, parcerias de pesquisa e curadoria de periódicos internacionais.

### 5.5. Mariana — Analista de Marketing da Unifor
* **Descrição:** Profissional responsável por zelar pela identidade visual, qualidade textual e segurança institucional dos canais digitais da Unifor.
* **Objetivos:** Garantir que toda página, edital ou guia publicado pela DRI siga os padrões gráficos da Unifor, não contenha erros ou riscos de imagem e respeite a LGPD.
* **Dores:** Publicações despadronizadas ou sem revisão editorial prévia.
* **Necessidades no PUMI:** Fila de revisão e aprovação editorial onde possa validar, solicitar ajustes ou aprovar a publicação dos conteúdos submetidos pela DRI.

---

## 6. Necessidades e Funcionalidades

A tabela abaixo mantém a organização por necessidades da visão original e registra a forma concreta como cada funcionalidade aparece no navegável. “Implementada” significa que o fluxo pode ser percorrido no protótipo; não significa que exista integração com sistemas institucionais ou processamento em servidor.

**Legenda de situação:**
- **Implementada (demonstração):** existe interação funcional no HTML, com dados em memória ou conteúdo de exemplo.
- **Parcial:** há tela, conteúdo ou fluxo inicial, mas falta parte do escopo previsto na visão.
- **Não implementada:** não foi identificada no código analisado; permanece como evolução futura.

### Necessidade 1 — Descobrir destinos, oportunidades e visibilidade internacional

| ID | Funcionalidade | Implementação observada no `index.html` | Situação | Atores | Valor |
|---|---|---|---|---|---|
| F1.1 | Portal integrado por jornadas | Página inicial com três jornadas (Estudante Unifor, International Student e Pesquisa e Docência), navegação principal e acesso às áreas informativas. A integração com o portal Unifor permanece como arquitetura-alvo. | Parcial | Todos os visitantes | Alto |
| F1.2 | Quiz / Assistente interativo de destinos | Questionário de quatro etapas sobre idioma, orçamento, cultura e objetivo. Ao concluir, leva à página de comparação de destinos. | Implementada (demonstração) | Estudante Unifor | Alto |
| F1.3 | Fichas comparativas de destinos | Página de comparação com sugestões ilustrativas e comparação de oportunidades selecionadas (até três), com instituição, destino, modalidade, idioma, prazo e situação. | Implementada (demonstração) | Estudante Unifor, visitante | Alto |
| F1.4 | Catálogo de oportunidades e mapa | Catálogo com busca textual, filtros por público/modalidade/situação/prazo, ordenação, detalhe de oportunidade; mapa-múndi, filtros regionais, ficha da instituição e catálogo por continente. | Implementada (demonstração) | Estudante Unifor, estudante estrangeiro, docente, visitante | Alto |
| F1.5 | Vitrine docente e publicação científica | Página de Pesquisa e Docência com artigos e detalhes de publicação; filtros por área; submissão docente por URL ou PDF; fila de curadoria no Marketing. | Parcial | Docente Unifor, Marketing | Alto |
| F1.6 | Indicadores agregados (LGPD) | Metas e números demonstrativos na página inicial; área DRI permite editar valores agregados da sessão. Não há integração com dados institucionais oficiais. | Parcial | Todos os visitantes, DRI | Médio |
| F1.7 | Histórias de mobilidade | Página inicial exibe quatro depoimentos de estudantes da Unifor. Não há cadastro de histórias nem depoimentos específicos de estrangeiros ou de bolsas de mobilidade. | Parcial | Todos os visitantes | Médio |

### Necessidade 2 — Orientar sobre regras legais, acadêmicas e contexto local

| ID | Funcionalidade | Implementação observada no `index.html` | Situação | Atores | Valor |
|---|---|---|---|---|---|
| F2.1 | Guia de saída e alertas consulares | Guia de Mobilidade de Saída para estudantes e docentes, com etapas e orientações sobre documentação, proficiência, seguro, visto e prazos. | Implementada (conteúdo demonstrativo) | Estudante Unifor, docente | Alto |
| F2.2 | Manual do estrangeiro e contexto Fortaleza | Arrival Guide em inglês, com regras de chegada, etapas de candidatura, filtros de cursos por idioma/área/semestre, dicas de moradia, bairros, planejamento de custos e contatos. | Parcial | Estudante estrangeiro | Alto |
| F2.3 | Quadro de regras inegociáveis vs. flexibilidades | Avisos de visto de estudante obrigatório e frequência mínima de 75%; os guias também diferenciam orientações gerais de decisões acadêmicas a confirmar com a DRI. | Implementada (informativa) | Estudante estrangeiro, estudante Unifor | Alto |
| F2.4 | Verificação preliminar de elegibilidade | Simulador com vínculo, curso, PMG, idioma, percentual concluído, passaporte e reprovações; compara as informações declaradas com critérios cadastrados das instituições. | Implementada (demonstração) | Estudante Unifor | Alto |
| F2.5 | Direcionamento para candidatura oficial | Detalhes de oportunidades e guias fornecem links para editais, parceiros e páginas institucionais. O protótipo não submete candidaturas aos sistemas externos. | Parcial | Estudante Unifor, estrangeiro, docente | Alto |
| F2.6 | Candidatura Incoming | O Arrival Guide apresenta instruções e contatos para estudantes internacionais, mas não existe formulário de candidatura/nomeação Incoming no código atual. | Não implementada | Estudante estrangeiro, DRI | Alto |
| F2.7 | Central de dúvidas / FAQ | O conteúdo de contato e os canais por setor são apresentados em Sobre a DRI e nos guias; não existe uma base de perguntas frequentes independente. | Não implementada como FAQ | Todos os públicos | Médio |

### Necessidade 3 — Registrar interesse e governar publicações (DRI + Marketing)

| ID | Funcionalidade | Implementação observada no `index.html` | Situação | Atores | Valor |
|---|---|---|---|---|---|
| F3.1 | Manifestação simplificada de interesse | Usuário autenticado abre modal na página de detalhe, confirma ciência e registra interesse. O código gera identificador demonstrativo, evita duplicidade ativa e mostra notificação temporária no canto inferior direito. | Implementada (demonstração) | Estudante Unifor, docente | Alto |
| F3.2 | Gestão de manifestações pela DRI | Painel DRI permite selecionar oportunidade/chamada, visualizar interesses e inscrições, marcar registros, alterar situação, registrar orientação/mensagem e consultar o histórico. | Implementada (demonstração) | Profissional da DRI | Alto |
| F3.3 | Gestão de rascunhos pela DRI | A DRI pode compor, salvar, editar e encaminhar esboços de notícias ao Marketing, acompanhando status e observações. A manutenção integral de editais e guias pela DRI não está contemplada no painel. | Parcial | Profissional da DRI | Alto |
| F3.4 | Fluxo de aprovação e publicação (Marketing) | Marketing recebe esboços, revisa checklist institucional, aprova ou solicita ajustes; também revisa publicações científicas, mantém convênios/guias e publica notícias demonstrativas. | Parcial | Analista de Marketing, DRI, docente | Alto |
| F3.5 | Gestão de tradução estratégica | O Arrival Guide contém conteúdo em inglês e os rascunhos podem indicar idioma, mas não existe workflow completo de tradução/revisão de todas as páginas. | Parcial | Profissional da DRI, Marketing | Médio |
| F3.6 | Inscrição na janela semestral | Modal “Intercâmbio Semestral 2027.1” com três etapas, filtro obrigatório por curso, escolha de instituição/vaga e formulário com matrícula, nome e e-mail institucional; apresenta confirmação e protocolo demonstrativo. | Implementada (demonstração) | Estudante Unifor, DRI | Alto |
| F3.7 | Acompanhamento pelo usuário | Minha DRI apresenta interesses, inscrições semestrais, mensagens/orientações e linha do tempo; permite iniciar o cancelamento de interesse. Minha DRI DOCENTE apresenta interesses e submissões científicas. | Implementada (demonstração) | Estudante Unifor, docente | Alto |
| F3.8 | Controle de acesso por perfil | Áreas de Estudante, Docente, DRI e Marketing são condicionadas ao perfil autenticado. O login é simulado com contas demonstrativas, sem SSO ou validação no diretório Unifor. | Parcial | Todos os perfis internos | Alto |

---

## 7. Regras de Negócio

| ID | Regra | Descrição e aplicação no navegável |
|---|---|---|
| **RN01** | **Governança de Publicação (Marketing)** | Esboços de notícias criados pela DRI são encaminhados para revisão do Marketing. A publicação demonstrativa depende da aprovação e do checklist editorial. A efetivação no portal oficial ainda não existe. |
| **RN02** | **Privacidade e Anonimização (LGPD)** | A área pública utiliza indicadores agregados e não exibe nomes, matrículas ou registros individuais. Dados inseridos em áreas restritas permanecem apenas na memória da sessão e não são enviados a servidor. A implantação deverá definir armazenamento, controle de acesso, retenção e base legal conforme LGPD. |
| **RN03** | **Obrigatoriedade de Visto de Estudante** | Conteúdos voltados à mobilidade de entrada alertam que a matrícula exige visto de estudante válido; passaporte ou visto de turismo, isoladamente, não substituem essa exigência. A orientação exibida deve ser validada pela área institucional competente antes da publicação oficial. |
| **RN04** | **Frequência Mínima Inegociável** | Os guias de chegada destacam frequência mínima de **75%** para aprovação nas disciplinas, além dos critérios de avaliação. |
| **RN05** | **Antecedência Consular e Prazos** | Guias e detalhes das oportunidades orientam o estudante a conferir carta de aceite, documentos, prazos consulares, seguro e passagens com antecedência. Datas e chamadas do protótipo são ilustrativas. |
| **RN06** | **Caráter Orientativo da Elegibilidade** | Simulador e autodeclaração apresentam compatibilidade preliminar com base nos dados informados e nos critérios demonstrativos cadastrados. Não garantem aprovação, vaga, bolsa ou substituem a conferência oficial da DRI. |
| **RN07** | **Escopo Viável de Idiomas** | O Arrival Guide em inglês contempla informações essenciais para incoming. A interface geral e as áreas administrativas permanecem majoritariamente em português; não há tradução integral nem workflow automatizado de tradução. |
| **RN08** | **Dados demonstrativos do protótipo** | Vagas, prazos, instituições, cursos, publicações, depoimentos, notícias e indicadores devem ser tratados como dados de demonstração até serem confirmados e autorizados pelos responsáveis institucionais. |
| **RN09** | **Dados transitórios na versão navegável** | As operações do protótipo são armazenadas no estado em memória da página. Recarregar ou encerrar a página restaura os dados iniciais e elimina alterações da sessão; esse comportamento não representa a persistência necessária para uma futura implantação. |
| **RN10** | **Autenticação de demonstração** | O controle de perfis simula acesso às áreas restritas. A versão de produção deverá substituir as credenciais demonstrativas por autenticação institucional segura, preferencialmente integrada ao SSO definido pela TI. |
| **RN11** | **Candidatura oficial separada da manifestação de interesse** | O registro de interesse em oportunidade e a inscrição demonstrativa na chamada semestral não substituem candidatura, nomeação, envio de documentos ou aceite oficial pelos canais da Unifor e da instituição de destino. |

---

## 8. Arquitetura e Diagramas

### 8.1. Diagrama de Jornadas e Funcionalidades do Protótipo

```mermaid
flowchart LR
    subgraph Publico["Público externo"]
        V[Visitante / Parceiro]
        S[Estudante Unifor]
        I[Estudante Estrangeiro]
        D[Docente Unifor]
    end

    subgraph Navegavel["Protótipo navegável index.html"]
        H[Início e jornadas]
        O[Oportunidades e detalhes]
        Q[Quiz e comparador]
        E[Simulador de elegibilidade]
        M[Mapa e catálogo de instituições]
        G[Guias de saída e Arrival Guide]
        J[Janela Semestral 2027.1]
        P[Pesquisa e Docência]
        SD[Minha DRI]
        FD[Minha DRI DOCENTE]
    end

    V --> H
    V --> O
    S --> H
    S --> O
    S --> Q
    S --> E
    S --> M
    S --> G
    S --> J
    S --> SD
    I --> H
    I --> G
    D --> P
    D --> O
    D --> FD

    O --> M
    O --> E
    O --> SD
    P --> FD
```

### 8.2. Diagrama de Gestão e Governança

```mermaid
flowchart LR
    subgraph DRI["Perfil Gestor DRI"]
        A[Consultar interesses e inscrições]
        B[Atualizar situação e orientar usuários]
        C[Consultar / editar indicadores]
        D[Compor, salvar e enviar esboços]
        E[Consultar histórico]
    end

    subgraph MK["Perfil Marketing"]
        F[Receber esboço]
        G[Revisar checklist editorial]
        H{Aprovar?}
        I[Publicar notícia no protótipo]
        J[Solicitar ajustes]
        K[Manter convênios e guias]
        L[Revisar publicação docente]
    end

    subgraph Docente["Perfil Docente"]
        N[Submeter artigo / publicação]
        O[Acompanhar situação da submissão]
    end

    D --> F --> G --> H
    H -->|Sim| I
    H -->|Não| J --> D
    N --> L --> O
    A --> B
    C --> E
    K --> E
```

### 8.3. Estrutura de Dados e Execução Atual

O protótipo mantém os registros em um objeto de estado da aplicação no navegador. Os dados iniciais de oportunidades, instituições, cursos, notícias, indicadores e publicações são carregados de estruturas definidas no próprio código. As operações feitas durante a navegação — por exemplo, registrar interesse, inscrever-se na janela demonstrativa, editar indicadores ou enviar esboço — atualizam esse estado em memória.

Não foram identificadas chamadas a API ou a backend para persistência, nem gravação de dados do usuário em `localStorage`/`sessionStorage`. Ao iniciar, o código também remove uma chave antiga de demonstração do `localStorage`; o funcionamento corrente não depende dela. Portanto, as operações são transitórias e são perdidas ao recarregar a página.

A autenticação de demonstração seleciona um perfil local e libera as telas correspondentes. Para a solução institucional, será necessário especificar e implementar autenticação, autorização por papel, persistência segura, trilhas de auditoria, integrações e rotinas de publicação.

---

## 9. Compatibilidade entre a Visão e o Navegável

O protótipo atende à função de **materializar e validar a experiência de navegação** das três frentes de valor definidas na Proposta de Valor original, mas não deve ser confundido com o produto institucional completo.

| Frente original da Proposta de Valor | Evidência no navegável | Complemento necessário para a solução institucional |
|---|---|---|
| **Descoberta Inteligente e Apoio à Decisão — Mobilidade de Saída** | Quiz de afinidade, comparador, catálogo, mapa de convênios, simulador, detalhes e registro de interesse. | Validar dados e critérios; conectar editais e convênios oficiais; integrar autenticação, persistência e processo institucional de candidatura. |
| **Acolhimento e Contexto Local — Mobilidade de Entrada** | Jornada internacional, Arrival Guide em inglês, regras de visto e frequência, consulta demonstrativa de cursos, moradia, custos e contato. | Criar candidatura/nomeação Incoming, ampliar e validar conteúdos, manter calendário e oferta acadêmica atualizados e definir tradução dos conteúdos prioritários. |
| **Visibilidade Acadêmica e Mobilidade Docente — Web Impact** | Página Pesquisa e Docência, vitrine científica, envio de publicação e fila de validação do Marketing. | Integrar repositório institucional e fontes bibliográficas, confirmar indicadores, formalizar autorização de divulgação e conectar os processos de mobilidade docente. |
| **Governança DRI + Marketing** | Painéis de gestão, esboços de notícias, checklist, aprovação/devolução, convênios, guias e histórico demonstrativo. | Persistir dados, definir permissões institucionais e integrar o processo de aprovação e publicação aos sistemas oficiais. |
| **Privacidade e conformidade** | Avisos de privacidade, ausência de envio de dados para servidor e indicadores públicos agregados. | Implementar segurança, armazenamento, retenção, auditoria, gestão de consentimento e avaliação formal de conformidade LGPD na implantação. |

**Conclusão de compatibilidade:** o documento de visão descreve o produto pretendido e seus objetivos institucionais; o `index.html` descreve o protótipo navegável que demonstra parte substancial dos fluxos. As duas perspectivas são compatíveis quando os recursos de demonstração e os itens ainda não implementados são identificados explicitamente, como nesta versão. A próxima evolução deve priorizar a validação dos dados pela DRI, a inclusão do fluxo Incoming e de conteúdo de dúvidas/histórias ainda ausentes, e a definição da arquitetura de autenticação e persistência com a equipe de TI.
