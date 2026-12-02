# Visão da Demanda (VD)

## Projeto: Portal da DRI Unificado de Oportunidades e Mobilidade Internacional

**Instituição:** Universidade de Fortaleza (Unifor)  
**Disciplina / Contexto:** T193-16 — Requisitos e Modelagem de Sistemas  
**Metodologia de Desenvolvimento:** Scrum  

---

## Histórico de Versões

| Data | Versão | Descrição | Autor |
|---|---:|---|---|
| 29/10/2026 | 1.0 | Criação inicial da visão da demanda do Portal da DRI Unificado de Oportunidades e Mobilidade Internacional. | Equipe 3 — Nicholas |
| 01/11/2026 | 1.1 | Revisão da visão, consolidação das frentes de Gestão de Oportunidades e Portal de Internacionalização e delimitação para MVP Scrum. | Equipe 3 |
| 10/11/2026 | 1.2 | Ajuste de perfis de acesso, funcionalidades, diagramas e histórias de usuário. | Equipe 3 |
| 23/11/2026 | 2.0 | **Revisão pós-entrevista com Stakeholder (DRI):** adequação à governança do Marketing, conformidade estrita com LGPD e regras de imigração/frequência (75%), integração ao ecossistema Unifor, inclusão de mobilidade docente/*web impact*, quiz interativo de destinos e guia de contexto local em Fortaleza. | Equipe 3 |
| 02/12/2026 | 3.0 | **Alinhamento à Implementação (`index.html`):** atualização integral de módulos, funcionalidades, regras de negócio, responsabilidades de perfis (Gestor DRI e Marketing) e arquitetura conforme a implementação funcional da aplicação web. | Equipe 3 |

> **Nota de Elaboração:** Esta versão consolida os requisitos institucionais da Diretoria de Relações Internacionais (DRI) da Unifor alinhados à implementação efetiva da aplicação (`index.html`). Regras legais (imigração/visto e LGPD), normas acadêmicas (frequência mínima de 75% e critérios mínimos de elegibilidade) e fluxos institucionais (validação em 7 critérios pelo Marketing) refletem tanto as diretrizes obrigatórias quanto o comportamento implementado no protótipo funcional em sessão volátil local.

---

## 1. Objetivo

Definir a visão, a proposta de valor, o escopo e os requisitos do **Portal da DRI Unificado de Oportunidades e Mobilidade Internacional**, concebido como um **módulo de expansão integrado ao ambiente digital oficial da Unifor e da Diretoria de Relações Internacionais (DRI)** — e não como um site externo separado.

O papel do sistema é **centralizar orientações práticas, facilitar a descoberta de destinos e oportunidades acadêmicas (discentes e docentes), disponibilizar simulação orientativa de elegibilidade e inscrição em chamadas semestrais, impulsionar a visibilidade científica internacional (*web impact*) e organizar o acompanhamento inicial de interesses com a DRI**, respeitando rigorosamente as diretrizes visuais e editoriais do **Departamento de Marketing**, a **Lei Geral de Proteção de Dados (LGPD)**, os padrões de **acessibilidade digital** e as normas legais de imigração e ensino superior.

---

## 2. Proposta de Valor

### 2.1. Visão

Ser a extensão digital oficial, confiável, acessível e integrada da internacionalização da Unifor: um ambiente orientativo onde estudantes da instituição, docentes e candidatos estrangeiros encontrem caminhos claros para **estudar e pesquisar no exterior**, **vivenciar a Unifor em Fortaleza** e **fortalecer o impacto internacional (*web impact*) da Universidade**.

### 2.2. Proposta de Valor para a DRI e para a Instituição

O Portal da DRI Unificado de Oportunidades e Mobilidade Internacional estrutura-se em três frentes estratégicas alinhadas à atuação real da DRI e materializadas na aplicação:

1. **Descoberta Inteligente, Elegibilidade e Apoio à Decisão (Mobilidade de Saída):** organiza editais (próprios e de parceiros como Santander), chamada destacada de **Intercâmbio Semestral** com filtro obrigatório por curso, **Mapa de Convênios interativo** com catálogo por continente, **Simulador de Elegibilidade** baseado em critérios acadêmicos objetivos e **Quiz/Comparador Interativo de Destinos** (idioma, orçamento, cultura e objetivo).
2. **Acolhimento e Contexto Local (Mobilidade de Entrada):** oferece ao estudante estrangeiro um guia bilíngue — incluindo o *Arrival Guide* em inglês — com catálogo filtrável de disciplinas em inglês/português, alertas destacados sobre visto e frequência, bairros próximos à Unifor, moradia, checklist de orçamento mensal e espaço de anotações de sessão.
3. **Visibilidade Acadêmica e Mobilidade Docente (*Web Impact*):** cria uma vitrine institucional para cooperação e intercâmbio de professores, destacando publicações científicas de referência da comunidade acadêmica da Unifor e orientações de integridade científica na escolha de periódicos internacionais.

**Valor entregue à DRI e à Unifor:**
* **Redução do atendimento repetitivo ("boca a boca" e e-mails básicos):** centralização de guias de saída e entrada lado a lado, diretório de contatos por setor (Outbound, Incoming, EducationUSA e Graduação em RI), fichas de instituições conveniadas e verificação preliminar de elegibilidade.
* **Mitigação de riscos legais e acadêmicos:** alertas explícitos sobre a obrigatoriedade do **visto de estudante** (evitando matrícula apenas com passaporte/turismo), sobre a regra inegociável de **75% de frequência mínima** e sobre os critérios acadêmicos mínimos para mobilidade de saída.
* **Conformidade com a governança institucional:** fluxo editorial estruturado em que o **Gestor DRI** elabora esboços de notícias e acompanha interesses/indicadores, enquanto o **Departamento de Marketing** valida esboços via checklist de 7 critérios, publica notícias e gerencia o cadastro de convênios, guias e URLs de localização no mapa.
* **Projeção internacional com privacidade e acessibilidade:** divulgação de 6 metas/indicadores quantitativos agregados sem expor dados pessoais (LGPD) e recursos globais de acessibilidade (alto contraste, ajuste de fonte e navegação por teclado).

---

## 3. Descrição da Demanda

A solução consiste em uma aplicação web responsiva (SPA) integrada à identidade visual e à estrutura oficial da Unifor, organizada por jornadas de público, com barra global de acessibilidade e sustentada por um **fluxo administrativo com governança de aprovação entre DRI e Marketing**.

### 3.1. Públicos e Jornadas Principais

* **Estude mundo afora com a Unifor (Estudantes da Unifor):** acessam o catálogo de oportunidades, inscrevem-se na chamada de **Intercâmbio Semestral** (com filtro obrigatório por curso), exploram o **Mapa de Convênios** e o **Catálogo por Continente**, utilizam o **Simulador de Elegibilidade**, fazem o **Quiz de Destinos** e o **Comparador**, consultam o **Guia de Saída**, registram manifestação de interesse e acompanham seus protocolos e linha do tempo em **Minha DRI**.
* **Do mundo para a Unifor (Estudantes Estrangeiros):** consultam o **Guia de Mobilidade de Entrada** e o **Arrival Guide (EN)** com orientações sobre visto obrigatório, frequência mínima de 75%, etapas de candidatura, catálogo filtrável de disciplinas em inglês/português, vida em Fortaleza (bairros e orçamento) e canais de acolhimento.
* **Docentes e Pesquisa Internacional (*Web Impact*):** acessam chamadas para docentes, visualizam o destaque e o repositório ilustrativo de publicações científicas da comunidade acadêmica da Unifor e consultam orientações sobre missões docentes e integridade científica em periódicos.
* **Gestão de Interesses e Indicadores (Gestor DRI):** acompanha inscrições semestrais e manifestações de interesse por oportunidade, controla registros **não vistos** (destacados visualmente) e **interesses marcados com pino**, atualiza status de atendimento, compõe **esboços de notícias** para envio ao Marketing e atualiza os **6 indicadores agregados**.
* **Governança Editorial, Convênios e Comunicação (Departamento de Marketing):** valida e publica esboços enviados pela DRI mediante **checklist obrigatório de 7 critérios** (ou devolve para ajustes com observação), publica e gerencia notícias diretamente na seção *Acontece na DRI*, e cadastra/edita/remove **instituições conveniadas, seus guias e URLs de mapa**.

### 3.2. Módulos do Produto

| Módulo | Rota / Acesso | Finalidade | Principais Recursos Implementados |
|---|---|---|---|
| **Portal Integrado Unifor** | `#/` | Apresentar as jornadas da DRI dentro da identidade visual da Unifor. | Hero institucional, 3 cartões de jornada, vitrine das 3 oportunidades mais recentes, atalhos para Quiz e Guias, seção dinâmica *Acontece na DRI* e faixa de **6 indicadores agregados (Metas 2026)**. |
| **Catálogo, Intercâmbio Semestral, Mapa e Simulador** | `#/oportunidades` (`?tab=oportunidades`, `mapa`, `elegibilidade`) e `#/oportunidades/:id` | Centralizar editais, chamada semestral, instituições conveniadas e verificação de elegibilidade. | Banner de **Intercâmbio Semestral 2027.1** com modal multi-etapa (filtro obrigatório de curso → formulário → protocolo); filtros por público, modalidade, situação, prazo e busca textual; **Mapa-Múndi SVG interativo** (zoom, pan, atalhos por região, arcos de Fortaleza) + **Catálogo por Continente** pesquisável; modais de **Guia da Instituição**; **Simulador de Elegibilidade** em tempo real; detalhe da oportunidade com verificação preliminar e registro de interesse. |
| **Quiz & Comparador de Destinos** | `#/quiz` e `#/comparador` | Apoiar o estudante da Unifor na escolha do destino ideal sem exigir login. | Quiz orientativo em 4 etapas (Idioma, Orçamento qualitativo, Cultura, Objetivo) com recomendação automática; tabela comparativa lado a lado (por resultado do quiz ou seleção manual no catálogo) com link direto às oportunidades do país. |
| **Guias de Mobilidade & Arrival Guide (EN)** | `#/guias` e `#/arrival-guide` | Prevenir erros legais/documentais e orientar a chegada em Fortaleza. | Página `/guias` em duas colunas (**Saída / Outgoing** e **Entrada / Incoming**) com alertas de visto, prazos consulares e 75% de frequência; `/arrival-guide` em inglês com navegação por âncoras, catálogo filtrável de disciplinas, guia de bairros/orçamento e bloco de anotação de sessão. |
| **Docentes e Pesquisa (*Web Impact*)** | `#/docentes` | Fomentar a mobilidade docente e a visibilidade científica institucional. | Hero com artigo em destaque da produção acadêmica, lista numerada de 5 publicações científicas de referência, cards de mobilidade docente e integridade em periódicos, e acesso às chamadas docentes. |
| **Sobre a DRI, Privacidade e Acessibilidade** | `#/sobre`, `#/privacidade`, `#/acessibilidade` | Garantir transparência, atendimento direto e inclusão digital. | Endereço, expediente, telefones, e-mails e 4 setores de atendimento (Outbound, Incoming, EducationUSA, Graduação em RI); política de privacidade (sessão volátil sem envio a servidores); barra superior persistente de **Alto Contraste** e **Escala de Fonte (A-, A+, A)**. |
| **Minha DRI (Estudante)** | `#/minha-dri` | Permitir ao estudante acompanhar seus protocolos registrados. | Lista unificada de inscrições no Intercâmbio Semestral e interesses em editais, visualização da linha do tempo (`Recebida` → `Em orientação` → `Concluída`) e cancelamento com preservação no histórico (`Cancelada`). |
| **Painel Gestor DRI** | `#/gestao` | Gerenciar manifestações de interesse, esboços de notícias e indicadores agregados. | Menu lateral com **Interesses** (sub-abas: *Inscrições e Interesses* com seletor por oportunidade, indicador de **não vistos** e atualização de status; *Interesses Marcados* via pino azul; *Esboço de Notícias para Marketing*) e **Indicadores** (edição dos 6 valores agregados). |
| **Painel Marketing** | `#/marketing` | Exercer governança editorial, publicar notícias e manter a base de convênios/guias. | 3 abas: *Aprovar esboços da DRI* (checklist obrigatório de 7 critérios ou devolução com comentário); *Convênios, Guias e Mapa* (CRUD de instituições conveniadas com prévia de mapa embarcada); *Publicar notícia direto* (criação e remoção de notícias na Home). |
| **Autenticação Demonstrativa e Painel Dev/Testes** | `#/login` e Seletor Flutuante | Permitir demonstração de perfis e verificação técnica das regras de negócio. | Login com credenciais demonstrativas para 5 perfis, alternador rápido de perfil no rodapé e **Painel Dev e Testes** (simulação de fluxos, geração de manifestação aleatória, CRUD de oportunidades de teste, suíte de 10 diagnósticos automatizados e snapshot JSON). |

### 3.3. Diretrizes de Experiência, Governança e Conformidade

* **Integração Institucional (Sem Site Isolado):** O Portal opera sob a identidade visual oficial da Unifor/DRI (sistema visual com tokens cromáticos institucionais) como módulo integrado ao portal da Universidade.
* **Governança Editorial e Divisão de Papéis (DRI + Marketing):** O Gestor DRI não publica notícias diretamente no ar; elabora esboços submetidos ao status `Aguardando Marketing`. O Marketing valida os esboços por meio de 7 critérios obrigatórios antes da publicação, além de deter autonomia para publicar notícias diretamente e gerenciar o cadastro de convênios, guias e URLs de mapa.
* **Conformidade Estrita com a LGPD e Privacidade por Padrão:** É proibida a exibição pública de nomes, matrículas ou dados individuais de estudantes. O portal exibe exclusivamente 6 indicadores quantitativos agregados. No ambiente de demonstração, todos os dados operam exclusivamente em memória da sessão (sem persistência em `localStorage` nem envio a servidores).
* **Separação entre Regra Legal Inegociável e Orientação Preliminar:** Normas legais e acadêmicas obrigatórias — **visto de estudante válido**, **75% de frequência mínima** e os **critérios mínimos obrigatórios de elegibilidade** — são destacadas de forma inequívoca, acompanhadas de aviso legal de que simulações e registros de interesse têm caráter orientativo e não substituem a conferência documental ou inscrição oficial.
* **Tradução Estratégica Priorizada:** O inglês é mantido de forma prioritária na jornada de entrada (*Arrival Guide*), regras obrigatórias de matrícula/frequência, catálogo de disciplinas e conteúdos bilíngues (`PT / EN`) submetidos no fluxo editorial.
* **Acessibilidade Integrada:** Controles globais de alto contraste e redimensionamento tipográfico (`A-`, `A+`, `A`), *skip-link*, foco visível, semântica ARIA e suporte a `prefers-reduced-motion` estão disponíveis em todas as telas.

---

## 4. Partes Interessadas

| Parte Interessada | Papel no Projeto | Necessidades e Responsabilidades |
|---|---|---|
| **Diretoria de Relações Internacionais (DRI)** | Stakeholder principal e área de negócio | Definir regras de mobilidade discente e docente; acompanhar inscrições semestrais e manifestações de interesse (triagem, status, marcação prioritária); redigir esboços de notícias para validação do Marketing; atualizar os indicadores agregados institucionais. |
| **Departamento de Marketing (Unifor)** | Stakeholder de governança, comunicação e curadoria | Validar identidade visual, qualidade textual, fontes oficiais, LGPD, regras legais e versão em inglês por meio do checklist de 7 critérios; aprovar ou devolver esboços da DRI; publicar notícias diretamente no portal; cadastrar e manter instituições conveniadas, guias e URLs de localização no mapa. |
| **Estudantes da Unifor** | Usuários finais (Mobilidade de Saída) | Explorar oportunidades e o Mapa de Convênios, simular elegibilidade, inscrever-se na chamada de Intercâmbio Semestral (com filtro por curso), usar o Quiz e Comparador de Destinos, consultar o Guia de Saída e acompanhar protocolos em Minha DRI. |
| **Estudantes Estrangeiros** | Usuários finais (Mobilidade de Entrada) | Consultar o Guia de Entrada e o *Arrival Guide* em inglês sobre visto obrigatório, frequência mínima de 75%, disciplinas ofertadas em inglês/português e vida em Fortaleza. |
| **Docentes da Unifor** | Usuários finais (Cooperação e Pesquisa) | Acessar chamadas docentes, consultar publicações científicas de referência da Unifor e orientações de integridade científica para periódicos internacionais (*web impact*). |
| **Equipe de TI / Infraestrutura Unifor** | Stakeholder técnico | Orientar futura integração com o portal institucional, hospedagem, autenticação (SSO), segurança e conformidade LGPD. |
| **Equipe de Desenvolvimento (Equipe 3)** | Equipe de projeto | Levantar e modelar requisitos, desenvolver o protótipo funcional (`index.html`), manter a suíte de testes diagnósticos internos e validar incrementos com os stakeholders. |

---

## 5. Personas

### 5.1. Lucas — Estudante da Unifor (Mobilidade de Saída)
* **Descrição:** Estudante de graduação interessado em intercâmbio, mas indeciso sobre qual país escolher e com dúvidas sobre requisitos acadêmicos, custos de manutenção e trâmites consulares.
* **Objetivos:** Verificar rapidamente se atende aos critérios mínimos (PMG ≥ 7,0, ≥ 30% do curso, passaporte válido, sem reprovações), filtrar vagas do Intercâmbio Semestral para o seu curso, comparar destinos e acompanhar o protocolo de interesse.
* **Dores:** Dúvida entre países; confusão entre passaporte e visto de estudante; incerteza sobre quais universidades conveniadas aceitam seu curso e nível de idioma.
* **Necessidades no Portal:** Simulador de elegibilidade, modal de inscrição no Intercâmbio Semestral filtrado por curso, Mapa de Convênios com catálogo por continente, Quiz/Comparador e painel *Minha DRI*.

### 5.2. Claire — Estudante Estrangeira (Mobilidade de Entrada)
* **Descrição:** Universitária estrangeira que deseja realizar mobilidade acadêmica na Unifor em Fortaleza.
* **Objetivos:** Entender em inglês como funciona a candidatura, filtrar disciplinas ofertadas em inglês/português por área e semestre, planejar moradia/orçamento em Fortaleza e cumprir as regras migratórias e acadêmicas.
* **Dores:** Falta de informações práticas sobre bairros próximos ao campus (Edson Queiroz, Aldeota, Meireles); risco de viajar sem visto de estudante adequado ou desconhecer a regra de 75% de frequência.
* **Necessidades no Portal:** *Arrival Guide* em inglês com catálogo filtrável de disciplinas, alertas claros sobre visto e 75% de frequência, orientações de vida em Fortaleza e bloco de anotações pessoais.

### 5.3. Camila — Profissional / Gestora da DRI
* **Descrição:** Gestora/analista da DRI que acompanha manifestações de interesse, organiza inscrições semestrais, redige comunicações institucionais e mantém os indicadores públicos atualizados.
* **Objetivos:** Identificar rapidamente novos interesses ainda não vistos, priorizar atendimentos com marcação, atualizar status de protocolos, enviar esboços de notícias bem estruturados ao Marketing e manter as 6 metas institucionais atualizadas sem expor dados pessoais.
* **Dores:** Volume alto de dúvidas básicas repetitivas; dificuldade de controlar quais interesses já foram visualizados e de alinhar publicações ao fluxo de aprovação do Marketing.
* **Necessidades no Portal:** Painel *Gestor DRI* com filtro por oportunidade, destaque de registros **Não vistos**, marcação com pino em *Interesses Marcados*, compositor de *Esboço de Notícias* e editor de *Indicadores agregados*.

### 5.4. Prof. Roberto — Docente da Unifor
* **Descrição:** Professor pesquisador interessado em cooperação internacional, mobilidade docente e publicação de artigos científicos no exterior.
* **Objetivos:** Consultar chamadas para docentes, visualizar exemplos de produção acadêmica internacional da Unifor e seguir boas práticas na seleção de periódicos qualificados.
* **Dores:** Dispersão de informações sobre chamadas docentes e falta de referência consolidada sobre cooperação e integridade científica (*web impact*).
* **Necessidades no Portal:** Seção dedicada *Docentes e Pesquisa* com destaque de publicação, repositório de referência, orientações de integridade editorial e acesso filtrado às oportunidades docentes.

### 5.5. Mariana — Analista de Marketing da Unifor
* **Descrição:** Profissional responsável por zelar pela identidade visual, qualidade textual, conformidade legal e atualização do portfólio institucional da DRI no portal da Unifor.
* **Objetivos:** Validar todos os esboços submetidos pela DRI sob critérios objetivos antes de irem ao ar, publicar notícias institucionais com agilidade e manter o cadastro de instituições conveniadas, guias e mapas atualizado e padronizado.
* **Dores:** Publicações sem revisão visual/editorial prévia, informações desatualizadas de convênios e risco de violação à LGPD ou às regras de visto/frequência.
* **Necessidades no Portal:** Painel *Marketing* com fila de revisão e checklist obrigatório de 7 critérios, devolução comentada para ajustes, publicação direta de notícias e CRUD completo de *Convênios, Guias e Mapa* com prévia geográfica.

---

## 6. Necessidades e Funcionalidades

### Necessidade 1 — Descobrir destinos, oportunidades, convênios e visibilidade internacional

| ID | Funcionalidade | Descrição | Escopo | Atores | Valor |
|---|---|---|---|---|---|
| F1.1 | Portal integrado por jornadas e notícias | Página inicial integrada à marca Unifor com 3 jornadas (*Estudante Unifor*, *International Student*, *Docentes*), 3 oportunidades mais recentes e seção dinâmica *Acontece na DRI* alimentada pelas publicações aprovadas/diretas do Marketing. | Incluída | Todos os visitantes | Alto |
| F1.2 | Catálogo de oportunidades com filtros e ordenação | Listagem de editais (próprios e parceiros como Santander) com busca textual, ordenação (*Prazo mais próximo* / *Ordem alfabética*), filtros por público, modalidade, situação e prazo, chips de status e seleção para comparação. | Incluída | Estudante Unifor, docente, visitante | Alto |
| F1.3 | Mapa de Convênios interativo e Catálogo por Continente | Mapa-múndi SVG interativo com pan, zoom, reset, atalhos por continente/região, arcos a partir de Fortaleza, tooltips e card da instituição selecionada, integrado ao **Catálogo por Continente** com busca própria e acesso ao **Guia da Instituição**. | Incluída | Todos os visitantes | Alto |
| F1.4 | Quiz de destinos (4 etapas) | Questionário orientativo sem login (Idioma, Orçamento qualitativo, Cultura e Objetivo) com barra de progresso e algoritmo de pontuação que sugere os 2 destinos mais compatíveis. | Incluída | Estudante Unifor, visitante | Alto |
| F1.5 | Comparador de destinos | Tabela comparativa lado a lado (idioma, manutenção estimada/mês, cultura, ponto positivo, ponto de atenção, instituições e visto) preenchida pelo Quiz ou por destinos marcados manualmente no catálogo. | Incluída | Estudante Unifor, visitante | Alto |
| F1.6 | Vitrine docente e produção científica (*Web Impact*) | Seção dedicada com artigo em destaque, lista de 5 publicações científicas de referência da comunidade acadêmica da Unifor, orientações de mobilidade docente e integridade científica em periódicos, além de link para chamadas docentes. | Incluída | Docente Unifor, visitante | Alto |
| F1.7 | Indicadores agregados (Metas 2026 — LGPD) | Faixa institucional exibindo 6 métricas numéricas agregadas (estudantes enviados, recebidos, traduções, disciplinas em língua estrangeira, exames de proficiência e dupla titulação), sem dados pessoais. | Incluída | Todos os visitantes | Médio |

### Necessidade 2 — Simular elegibilidade, orientar regras legais/acadêmicas e contexto local

| ID | Funcionalidade | Descrição | Escopo | Atores | Valor |
|---|---|---|---|---|---|
| F2.1 | Simulador de elegibilidade em tempo real | Aba dedicada em `/oportunidades?tab=elegibilidade` que avalia vínculo, curso na Unifor, PMG (slider 0–10), idioma/CEFR e 3 requisitos obrigatórios (≥ 30% do curso, passaporte válido, sem reprovações), bloqueando opções quando não atendidos os critérios mínimos e exibindo instituições compatíveis com pontos de atenção. | Incluída | Estudante Unifor | Alto |
| F2.2 | Verificação preliminar por edital | Formulário de autodeclaração na página de detalhe da oportunidade (vínculo, PMG e proficiência CEFR) com retorno imediato e aviso legal orientativo. | Incluída | Estudante Unifor | Alto |
| F2.3 | Guias de mobilidade lado a lado (Saída e Entrada) | Página `/guias` em duas colunas: *Guia de Mobilidade de Saída (Outgoing)* com alertas consulares (visto vs. passaporte) e *Guia de Mobilidade de Entrada (Incoming)* com alertas de visto obrigatório e 75% de frequência. | Incluída | Estudante Unifor, docente, estrangeiro | Alto |
| F2.4 | Arrival Guide (EN) e catálogo filtrável de disciplinas | Guia em inglês com âncoras, destaque para visto e 75% de frequência, catálogo de disciplinas filtrável por idioma, área e semestre, guia de vida em Fortaleza (bairros e orçamento) e campo de anotação de sessão. | Incluída | Estudante estrangeiro | Alto |
| F2.5 | Direcionamento oficial e diretório de contatos da DRI | Links para canais oficiais de candidatura nos editais e página *Sobre a DRI* com endereço, expediente, telefones, e-mails e 4 setores específicos (Outbound, Incoming, EducationUSA e Coordenação de RI). | Incluída | Todos os visitantes | Alto |

### Necessidade 3 — Inscrever-se em chamadas, acompanhar interesses e governar conteúdos (DRI + Marketing)

| ID | Funcionalidade | Descrição | Escopo | Atores | Valor |
|---|---|---|---|---|---|
| F3.1 | Inscrição no Intercâmbio Semestral (Modal Multi-etapa) | Faixa destacada na página de Oportunidades que abre fluxo em 3 etapas: (1) seleção obrigatória do curso na Unifor para filtrar instituições compatíveis e vagas abertas; (2) preenchimento de matrícula, nome e e-mail institucional; (3) emissão de protocolo (`SEM-27-...`). | Incluída | Estudante Unifor | Alto |
| F3.2 | Manifestação de interesse e painel Minha DRI | Registro de interesse na página do edital (mediante login e aceite do caráter orientativo, gerando protocolo `DRI-2026-...`), com acompanhamento em *Minha DRI* (lista unificada de inscrições semestrais e interesses, linha do tempo e cancelamento com histórico). | Incluída | Estudante Unifor | Alto |
| F3.3 | Gestão de interesses e inscrições pelo Gestor DRI | Seleção por oportunidade/chamada, banner e contador de registros **Não vistos** (destaque azul até atualização de status), alteração de status inline (`Inscrito`/`Em análise DRI`/`Aprovado` ou `Recebida`/`Em orientação`/`Concluída`/`Cancelada`) e marcação prioritária via pino azul na sub-aba *Interesses Marcados*. | Incluída | Gestor DRI | Alto |
| F3.4 | Composição de esboços de notícias pela DRI | Sub-aba *Esboço de Notícias para Marketing* permitindo ao Gestor DRI criar, editar, salvar rascunhos (`PT` ou `PT / EN`), enviar para revisão (`Aguardando Marketing`) e visualizar observações quando devolvidos para ajustes. | Incluída | Gestor DRI | Alto |
| F3.5 | Atualização de indicadores agregados | Aba *Indicadores* no painel do Gestor DRI para editar os 6 valores quantitativos agregados exibidos publicamente na página inicial. | Incluída | Gestor DRI | Médio |
| F3.6 | Revisão editorial com checklist de 7 critérios (Marketing) | Aba *Aprovar esboços da DRI* onde o Marketing só consegue publicar após marcar os 7 critérios obrigatórios (publicando imediatamente em *Acontece na DRI*), ou devolve ao Gestor DRI com justificativa obrigatória. | Incluída | Analista de Marketing | Alto |
| F3.7 | Gestão de convênios, guias e mapa (Marketing) | Aba *Convênios, Guias e Mapa* onde o Marketing cadastra, edita e remove instituições conveniadas, redige seus guias (resumo, moradia, documentação) e indexa a URL de localização com prévia de mapa embarcada, refletindo no Mapa, Catálogo por Continente e Simulador. | Incluída | Analista de Marketing | Alto |
| F3.8 | Publicação direta de notícias (Marketing) | Aba *Publicar notícia direto* permitindo ao Marketing publicar e remover notícias diretamente na seção *Acontece na DRI*. | Incluída | Analista de Marketing | Médio |

### Necessidade 4 — Garantir acessibilidade, privacidade e validação do protótipo

| ID | Funcionalidade | Descrição | Escopo | Atores | Valor |
|---|---|---|---|---|---|
| F4.1 | Recursos globais de acessibilidade | Barra fixa superior em todas as páginas com alternância de **Alto Contraste**, escala de fonte (`A-`, `A+`, `A`), *skip-link*, foco visível e página dedicada `/acessibilidade`. | Incluída | Todos os usuários | Alto |
| F4.2 | Transparência e privacidade de sessão | Página `/privacidade` detalhando a ausência de envio de dados a servidores, não identificação individual e uso exclusivamente em memória durante a sessão. | Incluída | Todos os usuários | Médio |
| F4.3 | Seletor de perfis e Painel Dev e Testes | Ferramentas de demonstração e validação: login demonstrativo (`/login`), alternador de perfis no rodapé e modal *Painel Dev e Testes* com simulação de fluxos, geração de manifestação aleatória, gestão de oportunidades de teste, suíte de 10 verificações diagnósticas e exportação de snapshot JSON. | Incluída (ambiente demo) | Equipe de Desenvolvimento / Avaliadores | Médio |

---

## 7. Regras de Negócio

| ID | Regra | Descrição |
|---|---|---|
| **RN01** *(Obrigatória)* | **Governança de Publicação (Marketing)** | Nenhum esboço de notícia ou conteúdo criado pela DRI pode ser publicado diretamente no ambiente público sem passar pelo status `Aguardando Marketing` e pela validação integral do Departamento de Marketing. |
| **RN02** *(Obrigatória)* | **Privacidade e Anonimização (LGPD)** | É estritamente proibida a divulgação pública de nomes, matrículas, fotos não autorizadas ou dados individuais de intercambistas; apenas estatísticas quantitativas agregadas são exibidas, e no ambiente demonstrativo nenhum dado pessoal é persistido fora da memória da sessão. |
| **RN03** *(Obrigatória)* | **Obrigatoriedade de Visto de Estudante** | Todo conteúdo voltado à mobilidade de entrada (*Guia de Entrada* e *Arrival Guide*) deve alertar que a matrícula na Unifor exige **visto de estudante válido**, não sendo permitida matrícula apenas com passaporte ou visto de turismo. |
| **RN04** *(Obrigatória)* | **Frequência Mínima Inegociável (75%)** | Os guias acadêmicos devem explicitar que a aprovação nas disciplinas da Unifor exige, além das notas requeridas, **frequência mínima obrigatória de 75%**, regra não negociável. |
| **RN05** | **Antecedência Consular e Prazos** | Editais, guias de saída e detalhes de oportunidades devem destacar que passaporte não substitui visto e que carta de aceite, documentação consular, seguro e passagens exigem planejamento antecipado. |
| **RN06** *(Obrigatória)* | **Caráter Orientativo da Elegibilidade e do Interesse** | A simulação/verificação preliminar de elegibilidade (incluindo PMG) e o registro de interesse são estritamente orientativos: não garantem vaga, bolsa ou aprovação e não substituem a conferência documental nem a candidatura oficial junto à DRI. |
| **RN07** | **Escopo Viável de Idiomas** | O idioma inglês é obrigatório nos conteúdos essenciais voltados ao público internacional (*Arrival Guide*, regras de visto/frequência e catálogo de disciplinas) e suportado de forma opcional (`PT / EN`) nos esboços editoriais. |
| **RN08** | **Critérios Mínimos Obrigatórios no Simulador de Elegibilidade** | Para estudantes de graduação e pós-graduação no Simulador de Elegibilidade, a compatibilidade com instituições exige o atendimento simultâneo de 4 critérios obrigatórios: **PMG ≥ 7,0** (escala 0 a 10), **mínimo de 30% do curso concluído**, **passaporte válido** e **nenhuma reprovação anterior no curso**; o não atendimento de qualquer item bloqueia a listagem e exibe os motivos. |
| **RN09** | **Filtro Obrigatório de Curso no Intercâmbio Semestral** | Na chamada de Intercâmbio Semestral (2027.1), a seleção do curso na Unifor é obrigatória na etapa 1 para filtrar em tempo real apenas as instituições conveniadas compatíveis com a graduação/área do estudante antes do preenchimento do formulário. |
| **RN10** | **Checklist de 7 Critérios e Devolução Justificada (Marketing)** | A aprovação de um esboço da DRI pelo Marketing exige a marcação dos **7 critérios obrigatórios** (identidade visual, clareza textual, links oficiais, imagens autorizadas/ausentes, ausência de dados pessoais, destaque a visto/frequência e versão essencial em inglês); para devolver um esboço (`Ajustes solicitados`), o preenchimento de comentário explicativo é obrigatório. |
| **RN11** | **Controle de Leitura (Não Visto / Visto) na Gestão DRI** | Toda nova inscrição semestral ou manifestação de interesse entra no painel do Gestor DRI marcada como **Não vista** (com destaque visual e contagem agregada) e passa automaticamente a **Visto** quando o Gestor DRI atualiza seu status. |

---

## 8. Arquitetura e Diagramas

### 8.1. Visão Arquitetural da Implementação (`index.html`)

A aplicação foi implementada como uma **Single-Page Application (SPA) autocontida** em arquivo único (`index.html`), utilizando **HTML5 semântico, CSS3 com Design Tokens (OKLCH)** e **JavaScript Vanilla (`"use strict"`)**, sem dependências externas de runtime:

* **Roteamento Client-Side por Hash:** gerencia todas as rotas públicas (`#/`, `#/oportunidades`, `#/oportunidades/:id`, `#/quiz`, `#/comparador`, `#/guias`, `#/arrival-guide`, `#/docentes`, `#/sobre`, `#/privacidade`, `#/acessibilidade`, `#/login`) e áreas restritas por perfil (`#/minha-dri`, `#/gestao`, `#/marketing`), com controle de acesso baseado na sessão ativa (`appState.auth`).
* **Estado Reativo em Memória (Volátil):** centralizado em `appState.store` (oportunidades, instituições conveniadas, inscrições semestrais, interesses, esboços de conteúdo, notícias publicadas, indicadores agregados, respostas do quiz e perfil do simulador), respeitando a RN02 ao não persistir dados pessoais em armazenamento permanente ou servidores.
* **Motor Geográfico e Visual Nativo:** mapa-múndi SVG projetado matematicamente (projeção equiretangular com arcos quadráticos a partir de Fortaleza, pan/zoom com escala compensada dos pinos) e assets gráficos embutidos via SVG Data URIs.
* **Motor de Regras e Diagnóstico:** funções puras de domínio (`evaluateEligibility`, `checkEligibility`, `canPublish`, `recommendDestinations`, `getFilteredSemestralVagas`) validadas continuamente pela suíte interna `runDevDiagnosticSuite` acessível no *Painel Dev e Testes*.

### 8.2. Diagrama de Casos de Uso e Governança

```mermaid
flowchart LR
    subgraph Perfis["Perfis de Acesso"]
        direction TB
        A1[Visitante / Público Geral]
        A2[Estudante Unifor]
        A3[Estudante Estrangeiro]
        A4[Docente Unifor]
        A5[Gestor DRI]
        A6[Analista de Marketing]
    end

    subgraph Modulos["Portal da DRI Unificado de Oportunidades e Mobilidade Internacional (SPA Integrada ao Portal Unifor)"]
        direction TB

        subgraph M1["Mod 01 — Descoberta, Mapa & Guias"]
            UC1([Usar Quiz 4 Etapas & Comparador])
            UC2([Consultar Editais, Mapa de Convênios & Catálogo por Continente])
            UC3([Acessar Guias Saída/Entrada & Arrival Guide EN + Disciplinas])
            UC4([Consultar Vitrine Docente & Publicações Científicas])
            UC5([Usar Acessibilidade: Alto Contraste & Fonte])
        end

        subgraph M2["Mod 02 — Elegibilidade, Inscrição & Minha DRI"]
            UC6([Simular Elegibilidade — 4 Critérios Obrigatórios])
            UC7([Inscrever-se no Intercâmbio Semestral — Filtro por Curso])
            UC8([Registrar Interesse em Edital & Acompanhar Minha DRI])
        end

        subgraph M3["Mod 03 — Gestão DRI"]
            UC9([Gerenciar Interesses, Não Vistos, Pino & Status])
            UC10([Compor & Enviar Esboços de Notícias])
            UC11([Atualizar 6 Indicadores Agregados])
        end

        subgraph M4["Mod 04 — Governança & Curadoria Marketing"]
            UC12([Validar Esboços da DRI — Checklist 7 Critérios])
            UC13([Publicar & Remover Notícias Diretamente])
            UC14([Gerenciar Convênios, Guias & URLs de Mapa])
        end
    end

    A1 --> UC1 & UC2 & UC3 & UC4 & UC5
    A2 --> UC1 & UC2 & UC3 & UC5 & UC6 & UC7 & UC8
    A3 --> UC2 & UC3 & UC5
    A4 --> UC2 & UC3 & UC4 & UC5
    A5 --> UC9 & UC10 & UC11
    A6 --> UC12 & UC13 & UC14
```

### 8.3. Fluxo Editorial (DRI → Marketing) e Ciclo de Inscrições/Interesses

```mermaid
flowchart TB
    subgraph Editorial["Fluxo Editorial de Notícias (RN01 / RN10)"]
        direction LR
        E1[Gestor DRI compõe Esboço] --> E2[Status: Rascunho]
        E2 --> E3[Enviar ao Marketing<br/>Status: Aguardando Marketing]
        E3 --> E4{Marketing valida<br/>7 critérios?}
        E4 -- Não / Comentário obrigatório --> E5[Status: Ajustes solicitados<br/>Retorna ao Gestor DRI]
        E5 --> E1
        E4 -- Sim (7/7 marcados) --> E6[Status: Publicado<br/>Exibido em Acontece na DRI]
        E7[Marketing publica notícia direta] --> E6
    end

    subgraph Interesses["Fluxo de Inscrição Semestral e Interesses (RN09 / RN11)"]
        direction LR
        I1[Estudante seleciona Curso<br/>ou Edital] --> I2[Registra Inscrição Semestral<br/>ou Interesse com Protocolo]
        I2 --> I3[Aparece em Minha DRI<br/>e no Painel Gestor DRI como Não visto]
        I3 --> I4[Gestor DRI marca com Pino<br/>e/ou atualiza Status]
        I4 --> I5[Registro categorizado como Visto<br/>e Linha do Tempo atualizada]
    end
```
