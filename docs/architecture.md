# BS CloudLab — Architecture

## 🇧🇷 Português

### 1. Visão geral

O BS CloudLab utiliza o ecossistema Microsoft como base para desenvolver e demonstrar soluções práticas de Cloud Computing e infraestrutura corporativa.

A arquitetura será construída de forma incremental, por meio de projetos independentes que posteriormente serão integrados em um ambiente corporativo de laboratório.

**Plataforma principal:** Microsoft Azure.

### 2. Domínios técnicos

A arquitetura está organizada em seis domínios:

| Domínio | Responsabilidade | Tecnologias |
|---|---|---|
| Cloud Governance | Organização, governança e custos | Azure Resource Manager, Resource Groups, Tags |
| Networking | Conectividade e segmentação de rede | Azure VNet, Subnets, NSG |
| Identity & Access | Identidade e controle de acesso | Microsoft Entra ID, RBAC |
| Compute & Storage | Processamento e armazenamento | Azure Virtual Machines, Azure Storage |
| Endpoint Management | Gerenciamento de dispositivos | Microsoft Intune, Windows 11 |
| Security & Operations | Segurança, monitoramento e administração | Azure Monitor, PowerShell |

### 3. Visão lógica da arquitetura

```text
                 BS CloudLab
                      |
                Microsoft Azure
                      |
        +-------------+-------------+
        |             |             |
    Governance    Networking    Identity
        |             |             |
    Resource      Virtual        Entra ID
    Groups        Network        RBAC
    Tags          Subnets
    Cost          NSG
    Management
        |
        +-----------------------------+
        |                             |
     Compute                       Storage
        |                             |
   Virtual Machines              Azure Storage
        |
   Security & Operations
        |
   Azure Monitor / PowerShell

        Endpoint Management
                 |
              Intune
                 |
             Windows 11
```

*Diagrama conceitual. As conexões e integrações serão implementadas e validadas ao longo dos projetos.*

### 4. Estratégia de implementação

A arquitetura será desenvolvida em quatro etapas:

**Etapa 01 — Infrastructure Foundation**
- Organização dos recursos Azure.
- Estrutura de rede e segmentação.
- Controles de segurança.
- Governança e custos.

**Etapa 02 — Identity & Endpoint Management**
- Estrutura de identidade.
- Controle de permissões.
- Gerenciamento de dispositivos.
- Políticas de segurança e conformidade.

**Etapa 03 — Cloud Infrastructure Operations**
- Provisionamento de recursos.
- Administração de sistemas.
- Armazenamento.
- Monitoramento e automação.

**Etapa 04 — Integrated Environment**
- Integração dos domínios.
- Validação de conectividade e permissões.
- Testes operacionais.
- Documentação da arquitetura final.

### 5. Segurança e governança

Os seguintes princípios serão aplicados durante a implementação:

- Least Privilege: conceder somente as permissões necessárias.
- Network Segmentation: separar componentes por função.
- Security by Design: considerar segurança desde o planejamento.
- Cost Management: avaliar custos antes e durante o provisionamento.
- Documentation: registrar configurações e decisões técnicas.
- Credential Protection: não armazenar senhas, tokens ou segredos no GitHub.

### 6. Ambiente e ferramentas

| Componente | Ferramenta |
|---|---|
| Cloud Platform | Microsoft Azure |
| Identity | Microsoft Entra ID |
| Endpoint Management | Microsoft Intune |
| Operating System | Windows 11 |
| Scripting | PowerShell |
| Version Control | Git |
| Repository | GitHub |

A utilização de serviços específicos dependerá de disponibilidade, licenciamento e avaliação de custos.

### 7. Estado da arquitetura

**Status atual:** Planned / Conceptual.

Esta documentação representa a arquitetura pretendida. Ela não significa que os recursos estejam provisionados ou que as integrações estejam funcionando.

As alterações serão registradas conforme a implementação e validação dos projetos.

---

## 🇺🇸 English

### 1. Overview

BS CloudLab uses the Microsoft ecosystem as its foundation to build and demonstrate practical Cloud Computing and enterprise infrastructure solutions.

The architecture will evolve incrementally through independent projects that will eventually be integrated into a laboratory enterprise environment.

**Primary platform:** Microsoft Azure.

### 2. Technical domains

| Domain | Responsibility | Technologies |
|---|---|---|
| Cloud Governance | Resource organization, governance, and cost management | Azure Resource Manager, Resource Groups, Tags |
| Networking | Network connectivity and segmentation | Azure VNet, Subnets, NSG |
| Identity & Access | Identity and access control | Microsoft Entra ID, RBAC |
| Compute & Storage | Computing and data storage | Azure Virtual Machines, Azure Storage |
| Endpoint Management | Device management | Microsoft Intune, Windows 11 |
| Security & Operations | Security, monitoring, and administration | Azure Monitor, PowerShell |

### 3. Implementation strategy

The architecture will be developed in four stages:

1. **Infrastructure Foundation:** resource organization, networking, security, governance, and cost management.
2. **Identity & Endpoint Management:** identity structure, access control, device management, and compliance.
3. **Cloud Infrastructure Operations:** compute, storage, monitoring, administration, and automation.
4. **Integrated Environment:** integration, operational validation, security testing, and final documentation.

### 4. Security and governance principles

- Least Privilege.
- Network Segmentation.
- Security by Design.
- Cost Management.
- Technical Documentation.
- Credential Protection.

### 5. Environment and tools

Microsoft Azure, Microsoft Entra ID, Microsoft Intune, Windows 11, PowerShell, Git, and GitHub.

Service availability and licensing requirements will be evaluated before implementation.

### 6. Architecture status

**Current status:** Planned / Conceptual.

This document describes the target architecture. It does not indicate that resources have already been deployed or integrations validated.

The architecture will be updated as projects are implemented and tested.
