# BS CloudLab — Technical Roadmap

## 🇧🇷 Português

### Objetivo

Este roadmap define a evolução do BS CloudLab por meio de projetos técnicos práticos. Cada projeto deverá demonstrar capacidade de planejamento, implementação, configuração, administração, troubleshooting e validação de soluções de infraestrutura e Cloud Computing.

O foco não é produzir conteúdo teórico, mas construir soluções técnicas documentadas e reproduzíveis.

### Project 01 — Azure Infrastructure Foundation

**Objetivo:** projetar e implementar a base de infraestrutura de uma organização no Microsoft Azure.

**Cenário:** uma empresa precisa estruturar seu ambiente inicial na nuvem, estabelecendo organização de recursos, segmentação de rede, controles de segurança e governança.

**Implementações previstas:**
- Organização de recursos com Resource Groups.
- Definição de nomenclatura e tags.
- Planejamento e implementação de uma Virtual Network (VNet).
- Criação e segmentação de subnets.
- Configuração de Network Security Groups (NSGs).
- Definição de regras de tráfego de rede.
- Configuração de governança e acompanhamento de custos.

**Evidências técnicas:**
- Arquitetura de rede implementada.
- Configurações dos recursos.
- Regras de segurança documentadas.
- Testes de conectividade e validação das regras.
- Registro de decisões técnicas e resultados.

**Status:** Planned.

---

### Project 02 — Identity & Endpoint Management

**Objetivo:** implementar uma estrutura de identidade, controle de acesso e gerenciamento de dispositivos utilizando tecnologias Microsoft.

**Cenário:** uma organização precisa controlar o acesso dos usuários aos recursos corporativos e estabelecer uma estratégia de gerenciamento de endpoints.

**Implementações previstas:**
- Estrutura de usuários e grupos no Microsoft Entra ID.
- Atribuição de funções e permissões utilizando RBAC.
- Configuração de políticas de acesso, quando houver licenciamento compatível.
- Integração com Microsoft Intune, conforme disponibilidade de licenças.
- Políticas de configuração e conformidade de dispositivos.
- Análise e validação dos controles de acesso.

**Evidências técnicas:**
- Estrutura de identidade configurada.
- Matriz de permissões.
- Políticas implementadas e seus resultados.
- Demonstração do gerenciamento de dispositivos, quando disponível.
- Testes de acesso e validação de segurança.

**Status:** Planned.

---

### Project 03 — Cloud Infrastructure Operations

**Objetivo:** provisionar, administrar e monitorar recursos computacionais e serviços de infraestrutura no Azure.

**Cenário:** a organização precisa hospedar workloads na nuvem, administrar recursos e monitorar a disponibilidade e o desempenho do ambiente.

**Implementações previstas:**
- Provisionamento de máquinas virtuais.
- Configuração de armazenamento.
- Administração de sistemas operacionais.
- Monitoramento de recursos com Azure Monitor.
- Coleta e análise de logs.
- Automação de tarefas administrativas utilizando PowerShell.
- Troubleshooting de falhas de infraestrutura e conectividade.

**Evidências técnicas:**
- Recursos provisionados e configurados.
- Scripts PowerShell funcionais.
- Configurações de monitoramento.
- Testes operacionais.
- Registros de troubleshooting e resolução de problemas.

**Status:** Planned.

---

### Project 04 — Integrated Enterprise Environment

**Objetivo:** integrar os componentes desenvolvidos nos projetos anteriores em um ambiente corporativo coerente.

**Cenário:** a organização precisa operar uma infraestrutura integrada, com conectividade, identidade, controle de acesso, recursos computacionais, segurança e monitoramento.

**Implementações previstas:**
- Integração entre rede e infraestrutura.
- Integração entre identidade e controle de acesso.
- Aplicação dos controles de segurança.
- Monitoramento operacional.
- Automação de tarefas recorrentes.
- Testes integrados e troubleshooting.
- Documentação da arquitetura final.

**Evidências técnicas:**
- Arquitetura integrada.
- Recursos e configurações funcionais.
- Testes de operação e segurança.
- Evidências de troubleshooting.
- Documentação técnica final e resultados.

**Status:** Planned.

---

### Critérios de conclusão dos projetos

Cada projeto será considerado concluído quando houver:

1. Requisitos técnicos definidos.
2. Arquitetura planejada e justificada.
3. Implementação realizada ou, quando necessário, simulada de forma claramente identificada.
4. Configurações documentadas.
5. Testes executados e resultados registrados.
6. Problemas encontrados e soluções documentadas.
7. Evidências técnicas organizadas no repositório.
8. Avaliação de segurança e custos.

### Princípios de execução

- Priorizar implementações reais e verificáveis.
- Utilizar recursos gratuitos ou de baixo custo sempre que possível.
- Avaliar custos antes de provisionar recursos.
- Não manter recursos pagos ativos sem necessidade.
- Não utilizar dados, credenciais ou infraestrutura corporativa.
- Documentar o que foi efetivamente implementado, sem declarar como concluído aquilo que não foi testado.

---

## 🇺🇸 English

### Purpose

This roadmap defines the evolution of BS CloudLab through hands-on technical projects. Each project is intended to demonstrate planning, implementation, configuration, administration, troubleshooting, and validation of cloud and IT infrastructure solutions.

The primary goal is to build documented and reproducible technical solutions rather than produce theoretical learning material.

### Project 01 — Azure Infrastructure Foundation

Design and implement the initial infrastructure foundation of an organization in Microsoft Azure.

**Key implementations:** resource organization, naming conventions, tagging, virtual networks, subnets, Network Security Groups, traffic rules, governance, and cost management.

**Technical evidence:** implemented network architecture, resource configurations, security rules, connectivity tests, and technical decisions.

**Status:** Planned.

### Project 02 — Identity & Endpoint Management

Implement identity, access control, and endpoint management using Microsoft technologies.

**Key implementations:** Microsoft Entra ID users and groups, RBAC, access policies, Microsoft Intune integration, device configuration, and compliance policies, subject to licensing availability.

**Technical evidence:** identity structure, permission matrix, implemented policies, device management demonstrations, and access validation.

**Status:** Planned.

### Project 03 — Cloud Infrastructure Operations

Provision, administer, and monitor computing and infrastructure resources in Azure.

**Key implementations:** virtual machines, storage, operating system administration, Azure Monitor, log analysis, PowerShell automation, and infrastructure troubleshooting.

**Technical evidence:** provisioned resources, functional scripts, monitoring configurations, operational tests, and troubleshooting records.

**Status:** Planned.

### Project 04 — Integrated Enterprise Environment

Integrate the components developed in previous projects into a coherent enterprise environment.

**Key implementations:** network and infrastructure integration, identity and access control, security, monitoring, automation, and integrated testing.

**Technical evidence:** integrated architecture, functional configurations, operational and security tests, troubleshooting records, and final technical documentation.

**Status:** Planned.

### Project Completion Criteria

Each project must include defined requirements, justified architecture, implementation, configuration records, executed tests, documented troubleshooting, technical evidence, and security and cost assessments.

**Execution principles:** prioritize verifiable implementations, control cloud costs, protect credentials and corporate information, and accurately distinguish implemented resources from planned or simulated components.
