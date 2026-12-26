# Architecture — BS CloudLab

## 🇧🇷 Português

### 1. Objetivo

Este documento apresenta a arquitetura lógica planejada para o BS CloudLab, identificando os principais componentes tecnológicos, suas responsabilidades e possíveis relações.

A arquitetura será evoluída conforme os módulos forem implementados e validados.

### 2. Visão arquitetural

O laboratório utilizará o ecossistema Microsoft como base tecnológica, com Microsoft Azure como plataforma inicial de Cloud Computing.

A arquitetura será organizada em domínios:

| Domínio | Responsabilidade | Tecnologias previstas |
|---|---|---|
| Identity | Gerenciamento de identidades e acessos | Microsoft Entra ID |
| Networking | Conectividade e segmentação de redes | Azure VNet, Subnets, NSG |
| Compute | Recursos de processamento | Azure Virtual Machines |
| Storage | Armazenamento de dados e arquivos | Azure Storage |
| Endpoint Management | Gerenciamento de dispositivos | Microsoft Intune |
| Security & Operations | Segurança, monitoramento e operação | RBAC, Azure Monitor, Compliance |
| Documentation | Versionamento e documentação técnica | Git, GitHub, Markdown |

### 3. Relação entre os componentes

Os componentes serão estudados e implementados de forma progressiva.

Exemplos de relações arquiteturais planejadas:

- Os recursos computacionais poderão utilizar redes virtuais e sub-redes para conectividade.
- Network Security Groups poderão controlar o tráfego de rede.
- O Microsoft Entra ID será utilizado para estudar identidade e controle de acesso.
- O RBAC será explorado para controlar permissões sobre recursos Azure.
- O Microsoft Intune será utilizado para estudar gerenciamento e conformidade de dispositivos.
- O Azure Monitor poderá apoiar atividades de monitoramento e diagnóstico.

Essas integrações serão avaliadas conforme os requisitos de cada implementação.

### 4. Princípios arquiteturais

- Segurança desde o planejamento (*Security by Design*).
- Princípio do menor privilégio (*Least Privilege*).
- Segmentação de redes.
- Controle de custos.
- Organização e padronização de recursos.
- Monitoramento e rastreabilidade.
- Documentação contínua.

### 5. Estratégia de implementação

A arquitetura será desenvolvida em quatro etapas:

1. Cloud Foundation — fundamentos, organização e serviços básicos do Azure.
2. Identity & Modern Workplace — identidade, dispositivos e gerenciamento de endpoints.
3. Cloud Infrastructure — redes, processamento, armazenamento e monitoramento.
4. Integrated Environment — integração e validação dos componentes.

### 6. Estado atual

**Status: Arquitetura conceitual — planejada.**

Os componentes descritos neste documento representam o escopo arquitetural pretendido. Não significa que os serviços já estejam implantados ou configurados.

A arquitetura será atualizada após decisões técnicas e implementações relevantes.

---

## 🇺🇸 English

### 1. Purpose

This document describes the planned logical architecture of BS CloudLab, identifying its main technology components, responsibilities, and potential relationships.

The architecture will evolve as the project modules are implemented and validated.

### 2. Architectural overview

The lab will use the Microsoft ecosystem as its technology foundation, with Microsoft Azure as its initial Cloud Computing platform.

The architecture will be organized into the following domains:

| Domain | Responsibility | Planned technologies |
|---|---|---|
| Identity | Identity and access management | Microsoft Entra ID |
| Networking | Network connectivity and segmentation | Azure VNet, Subnets, NSG |
| Compute | Computing resources | Azure Virtual Machines |
| Storage | Data and file storage | Azure Storage |
| Endpoint Management | Device management | Microsoft Intune |
| Security & Operations | Security, monitoring, and operations | RBAC, Azure Monitor, Compliance |
| Documentation | Version control and technical documentation | Git, GitHub, Markdown |

### 3. Component relationships

Components will be studied and implemented progressively.

Examples of planned architectural relationships:

- Compute resources may use virtual networks and subnets for connectivity.
- Network Security Groups may control network traffic.
- Microsoft Entra ID will be used to study identity and access management.
- RBAC will be explored to control permissions over Azure resources.
- Microsoft Intune will be used to study device management and compliance.
- Azure Monitor may support monitoring and troubleshooting activities.

These integrations will be evaluated according to each implementation's requirements.

### 4. Architectural principles

- Security by Design.
- Least Privilege.
- Network segmentation.
- Cost management.
- Resource organization and standardization.
- Monitoring and traceability.
- Continuous documentation.

### 5. Implementation strategy

The architecture will be developed in four stages:

1. Cloud Foundation — fundamentals, organization, and basic Azure services.
2. Identity & Modern Workplace — identity, devices, and endpoint management.
3. Cloud Infrastructure — networking, compute, storage, and monitoring.
4. Integrated Environment — component integration and validation.

### 6. Current status

**Status: Conceptual architecture — planned.**

The components described in this document represent the intended architectural scope. This does not mean that the services have already been deployed or configured.

The architecture will be updated following relevant technical decisions and implementations.
