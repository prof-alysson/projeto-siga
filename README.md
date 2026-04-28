# SIGA-Unitins — Documentação Técnica e Pedagógica do Projeto PIBIEX 2026/2-2027/1

> Documento complementar ao **Anexo I — Plano de Trabalho** submetido ao Edital **PROEX nº 06/2026 — PIBIEX**.
> Curso executor: **Bacharelado em Sistemas de Informação (BSI) — Câmpus Palmas/UNITINS**.
> Orientador: **Alysson** (a ser complementado).
> Vigência: **agosto/2026 a julho/2027**.

---

## Sumário

1. Visão geral
2. Como esta proposta foi construída a partir do edital
3. Justificativas das decisões estratégicas
4. Arquitetura técnica do SIGA-Unitins
5. Modelagem do domínio (DDD)
6. Stack tecnológica detalhada (Java/Quarkus, Angular, PostgreSQL)
7. Protocolo HTTP e desenho da API REST
8. Banco de dados — modelagem e justificativas
9. Segurança, LGPD e dados sensíveis em saúde
10. Engenharia de Software aplicada (qualidade, testes, CI/CD)
11. Plano pedagógico do bolsista
12. Métricas de sucesso e indicadores PROEX
13. Riscos e plano de mitigação
14. Próximos passos imediatos
15. Glossário

---

## 1. Visão geral

O **SIGA-Unitins** (Sistema Integrado de Gestão de Atendimentos da UNITINS) é uma plataforma web pública e modular cuja função é mediar, do início ao fim, o ciclo de vida do atendimento extensionista oferecido pelas Clínicas-Escola de **Fisioterapia** e **Psicologia** do Câmpus Palmas — desde o pré-agendamento on-line pelo cidadão até a coleta de indicadores institucionais de impacto social pela PROEX.

A proposta resolve, simultaneamente, três problemas distintos:

- **Problema operacional** — substituir filas presenciais e fichas em papel por um fluxo digital nativo, projetado para nascer junto com os cursos.
- **Problema regulatório** — garantir, por construção, conformidade com a **Lei nº 13.709/2018 (LGPD)**, dado que se trata de dados pessoais sensíveis em saúde (art. 5º, II).
- **Problema pedagógico** — oferecer ao discente do BSI uma experiência real de Engenharia de Software extensionista, alinhada à Resolução CNE/CES nº 7/2018 (curricularização da extensão).

---

## 2. Como esta proposta foi construída a partir do edital

O **Anexo I do Edital PROEX 06/2026** define, taxativamente, sete blocos obrigatórios na seção *Plano de Trabalho*: **Apresentação**, **Justificativa**, **Público-Alvo**, **Objetivos** (Geral e Específicos), **Metodologia**, **Cronograma** e **Referências**. Acima dessa estrutura, há um cabeçalho de **Identificação da Proposta** que classifica a ação em quatro dimensões cruzadas: **modalidade**, **área temática**, **eixo do PDI** e **metas do PDI**.

Cada uma dessas dimensões tem peso específico na avaliação. Mapeei as escolhas em duas tabelas para que fique transparente *por que* o documento ficou daquele jeito.

### 2.1. Mapa de classificação adotado

| Campo | Escolha | Por quê |
|---|---|---|
| Modalidade | **Projeto** | Conjunto articulado de atividades, com objetivo específico e prazo determinado (12 meses). É o enquadramento que melhor descreve o desenvolvimento e a implantação de um software com cronograma fechado. As outras opções (Curso, Prestação de Serviço, Produto Acadêmico) são enquadramentos menos abrangentes. |
| Área temática | **Tecnologia e Produção** | A natureza primária do trabalho do BSI é tecnológica. |
| Eixo do PDI | **Gestão, Negócios e Tecnologia** | Coerente com o curso executor (BSI, formação em gestão e tecnologia). |
| Metas do PDI | **Desenvolvimento Econômico** + **Responsabilidade Social** | Reduzir custo operacional da extensão (econômico) e ampliar serviços públicos de saúde (social). |
| Vinculação a comunidade externa | **Sim** | Cidadãos atendidos pelas Clínicas-Escola. |
| Vinculação a ação institucionalizada | **Sim** | Programas de atendimento das Clínicas-Escola de Fisioterapia e Psicologia. |

### 2.2. Mapeamento aos ODS

O edital exige descrever **ODS e Metas**, não apenas listar números. A escolha foi feita observando duas regras: cada ODS marcado deve ter conexão *direta* com uma feature do sistema, e não pode haver *cherry-picking* (escolher ODS sem evidência operacional).

| ODS | Meta vinculada | Feature do sistema que materializa |
|---|---|---|
| **3 — Saúde e Bem-Estar** | 3.8 (cobertura universal de saúde) | Pré-agendamento on-line + lista de espera |
| **4 — Educação de Qualidade** | 4.4 (habilidades técnicas e profissionais) | Capacitação dos bolsistas em Java/Quarkus, Angular, LGPD |
| **9 — Indústria, Inovação e Infraestrutura** | 9.c (acesso a TIC) | Plataforma web/mobile aberta e responsiva |
| **10 — Redução das Desigualdades** | 10.2 (inclusão) | Eliminação de barreira geográfica para agendamento |
| **17 — Parcerias** | 17.17 (parcerias eficazes) | Diálogo Universidade-Sociedade operacionalizado pelo sistema |

> **Dica didática:** essa matriz de impacto é parte do *artefato vivo* do projeto — deve ficar em `docs/ods-impact-matrix.md` no repositório do código e ser atualizada a cada sprint.

---

## 3. Justificativas das decisões estratégicas

### 3.1. Por que atender Fisioterapia **e** Psicologia desde o MVP?

Há duas escolas. A primeira recomenda *foco máximo* — escolher um curso, entregar um MVP excelente, escalar depois. A segunda recomenda *modelagem multi-curso desde o início* — porque "depois" tem custo não-linear (refatoração de modelo de dados, migração de schemas, adaptação de UI).

A escolha pelo **escopo duplo** é defensável porque:

- O modelo de dados é **substancialmente o mesmo** nas duas áreas: `Cidadão`, `Agendamento`, `Triagem`, `Atendimento`, `Sessão`, `Profissional`, `Discente`. O que muda é o **conteúdo dos formulários de triagem**, e isso é resolvido com **Strategy Pattern** + tabelas de configuração — não com forks de código.
- A janela política para entregar o sistema *junto com a abertura dos cursos* é única; perdê-la significa permitir o nascimento de planilhas paralelas que depois precisarão ser migradas.
- O risco do escopo duplo é mitigado por arquitetura modular: o "núcleo de agendamento" pode entrar em produção antes mesmo dos formulários de triagem estarem prontos.

### 3.2. Por que Quarkus e não Spring Boot?

Tanto Spring quanto Quarkus são alternativas legítimas. A escolha por **Quarkus** se justifica porque:

- **Performance e custo de infraestrutura** — Quarkus em modo nativo (GraalVM) inicia em milissegundos e consome até 10× menos memória que Spring Boot tradicional. Para uma universidade pública com servidores limitados, isso é decisivo.
- **Cloud-native first** — Quarkus foi desenhado para Kubernetes/containers desde o dia 1, o que reduz dívida técnica futura.
- **Stack moderna alinhada ao currículo** — adota MicroProfile, JAX-RS, Hibernate Panache (sintaxe Active Record), o que é ótimo material didático.
- **Diferencial de mercado** — bolsistas formados em Quarkus saem do projeto com competência rara e disputada.

A trade-off principal é **maturidade do ecossistema** menor que Spring. Mitigamos isso restringindo a stack a módulos *core* já estáveis há ≥3 anos.

### 3.3. Por que Angular e não React/Vue?

Angular é uma escolha "paterna" para projetos institucionais por três razões:

- **Opinionated por padrão** — força padronização (CLI, módulos, injeção de dependência), o que é didático para equipes rotativas como bolsistas.
- **TypeScript nativo** — alinhado a Java/Quarkus em tipagem forte.
- **Acessibilidade nativa via Angular Material** — encurta o caminho para WCAG 2.1 AA, requisito legal para serviços públicos digitais brasileiros (Decreto nº 9.094/2017 e Lei Brasileira de Inclusão).

---

## 4. Arquitetura técnica do SIGA-Unitins

A arquitetura segue o padrão **Hexagonal (Ports & Adapters)** de Alistair Cockburn, com três módulos de aplicação:

```
┌──────────────────────────┐         ┌──────────────────────────┐
│   Módulo Cidadão (SPA)   │         │  Módulo Acadêmico (SPA)  │
│   Angular 17 standalone  │         │   Angular 17 standalone  │
│   PWA / mobile-first     │         │   Painel docente/aluno   │
│   WCAG 2.1 AA            │         │   RBAC fine-grained      │
└────────────┬─────────────┘         └────────────┬─────────────┘
             │ HTTPS (TLS 1.3)                    │
             │ JSON / REST                        │
             ▼                                    ▼
        ┌────────────────────────────────────────────┐
        │     Módulo de Inteligência (API REST)      │
        │           Java 21 + Quarkus 3.x            │
        │  ┌─────────────────────────────────────┐   │
        │  │  Camada de Apresentação (JAX-RS)    │   │
        │  ├─────────────────────────────────────┤   │
        │  │  Camada de Aplicação (Use Cases)    │   │
        │  ├─────────────────────────────────────┤   │
        │  │  Domínio (DDD: Entidades + VOs)     │   │
        │  ├─────────────────────────────────────┤   │
        │  │  Infraestrutura (Adapters)          │   │
        │  └─────────────────────────────────────┘   │
        └────────────────────┬───────────────────────┘
                             │ JDBC
                             ▼
                  ┌────────────────────┐
                  │   PostgreSQL 16    │
                  │   row-level sec.   │
                  │   AES-256 at rest  │
                  └────────────────────┘
```

> **Por que hexagonal?** Porque isola o *núcleo do negócio* das tecnologias adjacentes. Se amanhã trocarmos PostgreSQL por outro banco, ou JAX-RS por gRPC, o domínio não muda. É um seguro arquitetural barato em projetos longevos.

---

## 5. Modelagem do domínio (DDD)

Adotamos **Domain-Driven Design** com **bounded contexts** explícitos. Cada contexto é um eixo de raciocínio independente, com sua própria linguagem ubíqua.

| Bounded Context | Responsabilidade | Linguagem ubíqua |
|---|---|---|
| **Identidade & Acesso** | Cadastro de cidadãos, discentes, docentes; autenticação; autorização | Conta, Sessão, Papel, Permissão |
| **Agendamento** | Agendar, remarcar, cancelar; gestão de slots | Slot, Agendamento, Espera |
| **Triagem** | Coleta padronizada de informações pré-atendimento | Anamnese, Questionário, Resposta |
| **Atendimento** | Registro do que aconteceu na sessão | Sessão, Evolução, Encaminhamento |
| **Indicadores** | Agregações para a PROEX | Indicador, Período, Recorte |

### 5.1. Entidades centrais (resumo)

- `Cidadao` — agregado raiz de Identidade. Contém CPF (criptografado), contatos, consentimentos LGPD.
- `Agendamento` — agregado raiz do contexto Agendamento. Possui `Slot`, `Cidadao`, `Status` (PRE_AGENDADO, CONFIRMADO, REALIZADO, CANCELADO, FALTOU).
- `Triagem` — agregado raiz do contexto Triagem. Vinculada a um `Agendamento`. Coleção polimórfica de `Resposta` (Strategy por tipo de questionário: fisioterápico ou psicológico).
- `Sessao` — agregado raiz do contexto Atendimento. Liga `Discente`, `DocenteSupervisor`, `Cidadao`, evolução textual.

### 5.2. Diagrama de classes (texto)

```
Cidadao (1) ─────< (N) Agendamento >──── (1) Slot
   │                       │
   │                       └────< (1) Triagem ─< (N) Resposta
   │                                      │
   │                                      └── QuestionarioId (Fisio | Psico)
   │
   └────< (N) ConsentimentoLGPD (versionado)
```

---

## 6. Stack tecnológica detalhada

### 6.1. Back-end — Java 21 + Quarkus 3.x

- **JDK 21 LTS** — `record`, `sealed classes`, `pattern matching for switch`, Virtual Threads (Project Loom). Os virtual threads especialmente permitem alta concorrência sem o custo de pools de threads tradicionais.
- **Quarkus 3.x** — runtime cloud-native baseado em GraalVM.
- **JAX-RS (RESTEasy Reactive)** — endpoints HTTP.
- **Hibernate ORM com Panache** — sintaxe *Active Record*-like sobre JPA. Reduz boilerplate, ótimo didaticamente.
- **SmallRye OpenAPI** — gera documentação OpenAPI 3 automaticamente a partir das anotações JAX-RS.
- **SmallRye JWT / OIDC** — autenticação baseada em token.
- **MicroProfile Health, Metrics, OpenTelemetry** — observabilidade nativa.
- **Flyway** — versionamento de schema do banco.

### 6.2. Front-end — Angular 17+

- **Standalone Components** — abandona o conceito de NgModule, simplifica a arquitetura.
- **Signals** — primitivo reativo nativo, alternativa idiomática a RxJS para estado local.
- **Angular Material + Angular CDK** — base de componentes acessíveis.
- **PrimeNG** — componentes complexos (DataTable, Calendar, Picker).
- **Cypress** — testes E2E.

### 6.3. Banco de dados — PostgreSQL 16

- Motor de armazenamento confiável, com **row-level security** (essencial para multi-tenant entre Fisioterapia e Psicologia).
- Suporte a **JSONB** para guardar respostas livres de questionário sem explosão de tabelas.
- Auditoria via *triggers* nativos.

### 6.4. DevOps

- **GitLab institucional** — repositório, *issues*, MR.
- **Pipeline CI/CD** — `build → unit-tests → integration-tests → SAST (SonarQube ou similar) → image-build → deploy-staging → manual-approval → deploy-prod`.
- **Docker** — imagem nativa Quarkus + nginx para o front.
- **Prometheus + Grafana** — métricas operacionais.
- **OpenTelemetry** — tracing distribuído.

---

## 7. Protocolo HTTP e desenho da API REST

A API segue o **Richardson Maturity Model nível 3** (HATEOAS) sempre que possível, e nível 2 sempre que viável.

### 7.1. Convenções

- Versionamento por **path**: `/api/v1/...`. Quebras de contrato exigem `/api/v2/...`.
- Métodos HTTP usados conforme **RFC 9110**:
  - `GET` — leitura, idempotente, *cacheable*.
  - `POST` — criação, **não** idempotente.
  - `PUT` — substituição completa, idempotente.
  - `PATCH` — atualização parcial (JSON Merge Patch — RFC 7396).
  - `DELETE` — remoção lógica (soft delete) por padrão.
- Status codes:
  - `200 OK`, `201 Created` (com header `Location`), `204 No Content`.
  - `400 Bad Request` (validação), `401 Unauthorized` (sem token), `403 Forbidden` (sem permissão).
  - `409 Conflict` (slot já agendado), `422 Unprocessable Entity` (regra de negócio).
- **Idempotência em POST de agendamento** via header `Idempotency-Key` (RFC draft).
- **Negociação de conteúdo** via `Accept` (`application/json` por padrão; `application/problem+json` para erros — RFC 7807).

### 7.2. Exemplos representativos

```
POST /api/v1/agendamentos
Content-Type: application/json
Authorization: Bearer <jwt>
Idempotency-Key: 1c8b2d4e-...

{
  "cpf": "...",
  "slotId": "uuid",
  "curso": "FISIOTERAPIA",
  "consentimentoLgpdVersao": "2026.1"
}

→ 201 Created
Location: /api/v1/agendamentos/c0a8...
```

```
GET /api/v1/agendamentos?status=CONFIRMADO&curso=PSICOLOGIA&page=0&size=20
Authorization: Bearer <jwt-de-docente>

→ 200 OK
{
  "content": [...],
  "page": 0, "size": 20, "totalElements": 87
}
```

Erros sempre em formato **Problem Details** (RFC 7807):

```
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/problem+json

{
  "type": "https://siga.unitins.br/errors/slot-indisponivel",
  "title": "Slot já agendado",
  "status": 422,
  "detail": "O slot 2026-09-15T14:00 já foi reservado às 14:23:01.",
  "instance": "/api/v1/agendamentos"
}
```

### 7.3. Segurança HTTP

- **HTTPS obrigatório** com TLS 1.3 — `Strict-Transport-Security` ativo.
- **CORS** restrito a origens institucionais.
- **CSP** estrito no Angular (sem `unsafe-inline`).
- Headers `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`.

---

## 8. Banco de dados — modelagem e justificativas

### 8.1. Esquema lógico (resumido)

```sql
-- Tabela de cidadãos atendidos (dados sensíveis cifrados)
CREATE TABLE cidadao (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cpf_hash        BYTEA NOT NULL UNIQUE,    -- hash determinístico para busca
    cpf_cifrado     BYTEA NOT NULL,           -- AES-256 reversível
    nome            VARCHAR(120) NOT NULL,
    data_nascimento DATE NOT NULL,
    telefone        VARCHAR(20),
    email           VARCHAR(120),
    criado_em       TIMESTAMPTZ DEFAULT NOW(),
    atualizado_em   TIMESTAMPTZ DEFAULT NOW(),
    excluido_em     TIMESTAMPTZ                -- soft delete
);

CREATE TABLE consentimento_lgpd (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cidadao_id     UUID NOT NULL REFERENCES cidadao(id),
    versao         VARCHAR(10) NOT NULL,        -- "2026.1"
    finalidade     VARCHAR(60) NOT NULL,        -- "ATENDIMENTO_FISIOTERAPIA" etc.
    concedido_em   TIMESTAMPTZ DEFAULT NOW(),
    revogado_em    TIMESTAMPTZ,
    base_legal     VARCHAR(40) NOT NULL         -- "art_11_II_a_LGPD"
);

CREATE TABLE slot (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    curso         VARCHAR(20) NOT NULL,         -- 'FISIOTERAPIA' | 'PSICOLOGIA'
    inicio        TIMESTAMPTZ NOT NULL,
    fim           TIMESTAMPTZ NOT NULL,
    capacidade    SMALLINT NOT NULL DEFAULT 1,
    discente_id   UUID NULL REFERENCES discente(id),
    docente_id    UUID NOT NULL REFERENCES docente(id),
    UNIQUE (curso, inicio, fim, discente_id)
);

CREATE TABLE agendamento (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cidadao_id         UUID NOT NULL REFERENCES cidadao(id),
    slot_id            UUID NOT NULL REFERENCES slot(id),
    status             VARCHAR(20) NOT NULL,
    consentimento_id   UUID NOT NULL REFERENCES consentimento_lgpd(id),
    criado_em          TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE (slot_id)              -- garante slot único na concorrência
);
```

### 8.2. Decisões e suas razões

- **`UUID v4` em toda PK** — evita enumeração previsível de URLs (`/agendamentos/1`, `/agendamentos/2` …), o que é uma vulnerabilidade clássica conhecida como **IDOR** (Insecure Direct Object Reference).
- **CPF cifrado + hash determinístico** — não armazenar CPF em claro, mas permitir busca exata. Usa `pgcrypto`.
- **Soft delete** — preserva histórico para auditoria PROEX, mas torna o registro invisível à aplicação.
- **`UNIQUE (slot_id)` em `agendamento`** — proteção a nível de banco contra *race conditions* clássicas: dois POSTs simultâneos no mesmo slot não podem ambos vencer.
- **`row_security = on` + políticas RLS** — discente de Fisioterapia não acessa registros de Psicologia, mesmo se a aplicação tiver bug.

---

## 9. Segurança, LGPD e dados sensíveis em saúde

### 9.1. LGPD — base legal

Dados de saúde são **dados pessoais sensíveis** (art. 5º, II). Seu tratamento exige:

- Base legal específica do **art. 11**. No nosso caso, **art. 11, II, "f"** (tutela da saúde, em procedimento realizado por profissionais de saúde, serviços de saúde, ou autoridade sanitária) é a base legal primária; subsidiariamente, **art. 11, I** (consentimento específico e destacado) para finalidades não-clínicas como envio de pesquisa de satisfação.
- **Princípios** (art. 6º) operacionalizados:
  - **Finalidade** — cada feature do sistema declara a finalidade no banco.
  - **Adequação e necessidade** — coletar o mínimo possível (não pedir endereço se não for usar).
  - **Transparência** — política de privacidade pública, na home do Módulo Cidadão.
  - **Segurança** — controles técnicos descritos abaixo.
  - **Não discriminação** — o sistema não usa dados para limitar atendimento.

### 9.2. Controles técnicos

- **Em trânsito** — TLS 1.3, certificados Let's Encrypt ou ICP-Brasil.
- **Em repouso** — disco cifrado (LUKS) + cifragem de coluna no PostgreSQL para CPF e dados clínicos via `pgcrypto`.
- **Logs** — sem PII (nada de CPF, nome em log).
- **Acesso** — RBAC granular: `CIDADAO`, `DISCENTE_FISIO`, `DISCENTE_PSICO`, `DOCENTE_FISIO`, `DOCENTE_PSICO`, `COORDENADOR`, `PROEX`, `ADMIN`.
- **Auditoria** — tabela `audit_log` registra todo acesso a dados sensíveis (quem, quando, qual registro).

### 9.3. Controles organizacionais

- **RIPD (Relatório de Impacto à Proteção de Dados)** — submetido ao DPO/Encarregado da Unitins antes do go-live.
- **Plano de Resposta a Incidentes** — fluxo de comunicação à ANPD em até 2 dias úteis (Resolução ANPD nº 15/2024).
- **Política de Retenção** — dados ativos por 10 anos (compatível com obrigações sanitárias); após isso, anonimização.

---

## 10. Engenharia de Software aplicada

### 10.1. Qualidade

ISO/IEC 25010 como referência. Atributos prioritários:

- **Funcionalidade** — cobertura de casos de uso pelo product owner.
- **Confiabilidade** — uptime alvo 99% no ano (excluídas janelas de manutenção).
- **Usabilidade** — WCAG 2.1 AA + teste com cidadãos reais.
- **Performance** — `p95 < 500ms` para endpoints de leitura, `p95 < 1s` para escrita.
- **Manutenibilidade** — cobertura de testes ≥ 70% nas regras de negócio.
- **Segurança** — *threat model* STRIDE documentado.

### 10.2. Testes

- **Unitários** — JUnit 5 + AssertJ no back, Jasmine no front.
- **Integração** — Testcontainers (Postgres real em container).
- **End-to-end** — Cypress, com cenários BDD (Gherkin).
- **Carga** — JMeter, antes do go-live.
- **Segurança** — SAST (SonarQube/Semgrep) no pipeline; DAST (OWASP ZAP) trimestral.

### 10.3. Branching e CI/CD

- **GitFlow simplificado** — `main` (produção), `develop` (homologação), feature branches.
- **MR (Merge Request)** com revisão obrigatória do orientador antes do merge — *aprendizado direto* do bolsista.
- **Conventional Commits** + `CHANGELOG.md` automático.

---

## 11. Plano pedagógico do bolsista

O bolsista PIBIEX cumpre 20h/semana e tem 12 meses de bolsa. O desenho pedagógico é em três trilhas paralelas:

### Trilha 1 — Engenharia de Software (60% do tempo)
- Sprints de implementação supervisionada, com code review pelo orientador.
- Estudo guiado de Quarkus, Angular, PostgreSQL.
- Entregáveis: features de produção, testes automatizados, documentação técnica.

### Trilha 2 — Extensão e regulação (25% do tempo)
- Leitura crítica da Política Nacional de Extensão.
- Leitura comentada da LGPD.
- Participação em reuniões com Fisioterapia e Psicologia.

### Trilha 3 — Comunicação científica (15% do tempo)
- Elaboração do **Relato de Experiência** para a Revista de Extensão Unitins.
- Resumo para o **Colóquio PROEX/Unitins**.
- Co-autoria em artigo para evento da SBC (ERI-CO/WEI ou correlato).

> **Avaliação contínua**: reunião semanal de 1h (segunda-feira) com o orientador; revisão mensal de progresso; relatório semestral à PROEX.

---

## 12. Métricas de sucesso e indicadores PROEX

### 12.1. KPIs do projeto

| Métrica | Alvo (12 meses) |
|---|---|
| Plataforma em produção | Sim, até o 9º mês |
| Cidadãos cadastrados | ≥ 600 |
| Atendimentos registrados via SIGA | ≥ 600 |
| Redução de filas presenciais | ≥ 70% |
| Cobertura de testes | ≥ 70% |
| Uptime | ≥ 99% |
| Conformidade LGPD (RIPD aprovado) | Antes do go-live |
| Publicações | ≥ 1 relato + 1 resumo + 1 artigo |

### 12.2. Indicadores PROEX gerados pelo sistema

- Atendimentos por curso, por mês, por bairro.
- Faixa etária da população atendida.
- Tempo médio entre pré-agendamento e atendimento.
- Taxa de absenteísmo.
- Indicadores de impacto social (autorrelato pós-atendimento).

---

## 13. Riscos e plano de mitigação

| Risco | Probabilidade | Impacto | Mitigação |
|---|---|---|---|
| Bolsista evadir do projeto | Média | Alto | Vagas para voluntários previstas; documentação técnica viva |
| Incidente de vazamento de dados | Baixa | Crítico | RIPD + auditoria + SAST/DAST + plano de resposta |
| Atraso de homologação clínica | Média | Médio | MVP modular: agendamento entra antes da triagem completa |
| Mudança regulatória (ANPD) | Baixa | Médio | Acompanhamento contínuo; arquitetura desacoplada |
| Indisponibilidade de servidor institucional | Baixa | Alto | Plano B: container em provedor *cloud* com SLA |

---

## 14. Próximos passos imediatos

Para fechar a submissão do edital, é necessário:

1. **Preencher os campos pessoais** do Anexo I (RG, CPF, e-mail institucional, matrícula do bolsista, etc.).
2. **Preencher e assinar** os Anexos II (declaração de não estar em afastamento) e III (termo de compromisso do orientador).
3. **Coletar a assinatura** do(a) Coordenador(a) do curso de BSI.
4. Submeter conforme cronograma do edital.

Tecnicamente, antes do `kick-off` em agosto/2026, recomenda-se:

- Criar repositório GitLab institucional com `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `LICENSE` (MIT).
- Provisionar instâncias de homologação e produção.
- Agendar primeira reunião de elicitação com coordenadores de Fisioterapia e Psicologia.

---

## 15. Glossário

- **API REST** — interface HTTP que expõe recursos como URIs e usa verbos HTTP padronizados.
- **DDD (Domain-Driven Design)** — abordagem de modelagem em que o código reflete fielmente o vocabulário do negócio.
- **HATEOAS** — *Hypermedia as the Engine of Application State*; respostas trazem links de navegação.
- **JWT** — *JSON Web Token*, formato compacto e auto-contido para tokens.
- **LGPD** — Lei Geral de Proteção de Dados (Lei nº 13.709/2018).
- **MVP** — *Minimum Viable Product*; menor entrega capaz de validar a hipótese central.
- **ODS** — Objetivos de Desenvolvimento Sustentável (Agenda 2030 da ONU).
- **PDI** — Plano de Desenvolvimento Institucional da Unitins.
- **PROEX** — Pró-Reitoria de Extensão.
- **RBAC** — *Role-Based Access Control*; autorização por papéis.
- **RIPD** — Relatório de Impacto à Proteção de Dados.
- **SAST/DAST** — *Static / Dynamic Application Security Testing*.
- **WCAG** — *Web Content Accessibility Guidelines* do W3C.

---

*Documento elaborado como apoio à proposta submetida ao Edital PROEX nº 06/2026 — PIBIEX 2026/2-2027/1.*