# Ítalo Bruno

**Engenharia de Software, Segurança Aplicada & Automação com Agentes de IA**  
Imperatriz - MA, Brasil · Estudante de Engenharia de Software

Escrever código sintaticamente funcional ficou barato. O gargalo real da computação hoje está em **arquitetura, evolução segura de sistemas existentes (*brownfield*), conformidade com dados sensíveis e verificação determinística** do que vai para produção.

Meu foco é construir, auditar e endurecer software onde o erro custa caro — combinando fundamentos de ciência da computação com orquestração disciplinada de agentes de IA sob revisão humana e testes automatizados.

---

## Como eu trabalho

- **Evolução *brownfield*:** analisar, testar e otimizar sistemas existentes sem reescrever o que já funciona em produção.
- **Segurança e privacidade por design:** menor privilégio, autenticação/autorização (JWT, RBAC), integridade criptográfica (SHA-256 / HMAC-SHA256), *Zero-Data Retention* e conformidade LGPD desde a modelagem.
- **Orquestração multi-agente com verificação:** uso de agentes de IA em ambiente Linux isolado (VM/containers), com divisão clara de escopo, controle de custo e validação por evidência executável (suítes de teste, checagem estática e logs de auditoria).
- **Rigor de escopo:** separação explícita entre o que está implementado e validado, o que opera em *mock/sandbox* e o que ainda é plano futuro.

---

## Stack Principal

![Java 21](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot 3](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Python 3.11+](https://img.shields.io/badge/Python_3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tauri v2](https://img.shields.io/badge/Tauri_v2-24C8DB?style=flat-square&logo=tauri&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

- **Backend & Dados:** Java 21 (Spring Boot 3, HAPI FHIR R4), Python 3.11+ (FastAPI, Pydantic, SQLAlchemy, Alembic, Pandas, Pytest), PostgreSQL, Redis, SQLite (modo WAL).
- **Frontend & Desktop:** React, TypeScript (modo estrito), Vite, Tailwind CSS, Tauri v2 (Rust / WebView2).
- **Infraestrutura & Base:** Docker, Docker Compose, Linux, Git, C (estruturas de dados, memória e ponteiros).
- **Segurança Aplicada:** JWT, RBAC, bcrypt, HMAC-SHA256 / SHA-256, auditoria imutável, OWASP Top 10 e LGPD.

---

## Projetos Selecionados

### 1. [Financial Audit Engine](https://github.com/Ib098/Financial-Audit-Parsing-Engine-Python-Pandas-OpenPyXL-Pytest-) · `Público`
- **Problema resolvido:** auditoria lógica e conciliação de relatórios financeiros brutos, despadrão ou corrompidos, sem expor dados sensíveis a servidores externos.
- **Arquitetura e decisões técnicas:** execução *client-side* em memória com algoritmo linear `O(n)` para detecção de delimitadores e normalização, além de pipeline de sanitização prévia.
- **Camada de segurança / LGPD:** política estrita de *zero-data retention* (processamento local no navegador sem custo de servidor nem armazenamento de arquivos).
- **Status real:** código aberto e demonstração em produção <!-- substitua este comentário pelo link real da sua demo: ([Demonstração em produção](URL)) -->.

### 2. [extrator-publico](https://github.com/Ib098/extrator-publico) · `Público`
- **Problema resolvido:** extração incremental confiável de dados públicos e editais, evitando duplicidades e falsas remoções causadas por instabilidades na fonte.
- **Arquitetura e decisões técnicas:** motor agendável em Python utilizando *Adapter Pattern*, validação de contratos com Pydantic, persistência em SQLite (modo WAL) e trava *Circuit Breaker* contra falsas remoções.
- **Camada de segurança / integridade:** rastreio de alterações por hash SHA-256 e isolamento do núcleo em relação aos adaptadores externos.
- **Status real:** Fase 1 concluída (servidor *mock* + 198 testes automatizados + auditorias de QA/AppSec); Fase 2 (adaptador real para a API do PNCP) em evolução.

### 3. Axiom Health API · `Privado (Case Study)`
- **Problema resolvido:** interoperabilidade clínica entre sistemas de saúde (SUS e rede privada) mantendo o paciente como controlador do acesso aos próprios dados.
- **Arquitetura e decisões técnicas:** Java 21, Spring Boot 3.3.5, HAPI FHIR R4, PostgreSQL 16 + Flyway, Redis 7 em modo *RAM-only* (TTL de 15 min), React/TypeScript/Vite e Docker Compose.
- **Camada de segurança / LGPD:** *Zero-Data Retention* (nenhum dado clínico ou *Bundle* FHIR é persistido no PostgreSQL), pseudonimização de CPF (Módulo 11 + HMAC-SHA256 com *pepper*), tokens JWT efêmeros via QR Code (15 min) e trilha de auditoria forense.
- **Status real:** MVP validado em ambiente de ensaio com dados sintéticos. Integração com a RNDS opera em modo *mock/sandbox* (aguardando certificado ICP-Brasil/mTLS) e leitura óptica via webcam está em estágio experimental.

### 4. Central de Serviços e Inventário de Componentes · `Privado (Case Study)`
- **Problema resolvido:** gestão de ordens de serviço, rastreabilidade de peças/componentes e emissão de laudos técnicos com garantia de integridade para assistências técnicas.
- **Arquitetura e decisões técnicas:** FastAPI (Python 3.11+), SQLAlchemy assíncrono, Alembic, PostgreSQL/SQLite, React 18 + TypeScript + Vite e empacotamento desktop nativo via Tauri v2 (Rust / WebView2).
- **Camada de segurança / integridade:** JWT HS256 com *refresh rotation* e detecção de reuso, bcrypt (cost 12), RBAC (`admin`, `tecnico`, `atendente`), trilha de auditoria imutável (`audit_logs`), máquina de estados protegida para peças e laudos em PDF com hash SHA-256.
- **Status real:** aplicação funcional em modo *single-tenant*, em preparação para pilotos presenciais. Arquitetura *multi-tenant* e licenciamento offline ficam no roadmap.

> Código de projetos comerciais e sensíveis permanece privado. Para avaliação técnica ou arquitetura, é possível disponibilizar demonstração controlada com dados sintéticos ou documentação sem exposição de segredos.

---

## Frentes de Pesquisa & Estudos Contínuos

A divisão do meu esforço acompanha três horizontes técnicos para evitar dispersão entre entrega prática e estudo de longo prazo:

| Horizonte | Foco | Escopo |
| :--- | :--- | :--- |
| **60% · Hoje** | Base produtiva | Arquitetura *brownfield*, segurança por design, LGPD/ZDR e orquestração de agentes com testes determinísticos. |
| **30% · Médio prazo** | Alta barreira técnica | Engenharia reversa e AppSec assistidos por IA — ciclo ofensivo em alvos próprios para entender superfícies de ataque e endurecer APIs, arquitetura e binários. |
| **10% · Longo prazo** | Fronteira pós-IA | Criptografia pós-quântica (PQC), fundamentos de computação quântica e arquiteturas eficientes não-binárias (como modelos ternários `-1, 0, +1`). |

---

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/%C3%ADtalo-bruno-155b73167)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Ib098)
[![Email](https://img.shields.io/badge/Email-italo__bruno2021%40hotmail.com-0078D4?style=flat-square)](mailto:italo_bruno2021@hotmail.com)
