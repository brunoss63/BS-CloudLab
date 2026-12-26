# Projeto 01 — Fundação de Infraestrutura no Azure
# Project 01 — Azure Infrastructure Foundation

**Portfólio / Portfolio:** BS CloudLab  
**Organização / Organization:** Veltrix Group (empresa fictícia / fictional enterprise)  
**Plataforma / Platform:** Microsoft Azure  
**Região / Region:** Brazil South  
**Status:** Infraestrutura implantada — validação técnica em andamento  
**Status:** Infrastructure deployed — technical validation in progress

---

## 1. Objetivo / Objective

**PT-BR**

Projetar e implementar a infraestrutura de rede inicial da Veltrix Group no Microsoft Azure, estabelecendo segmentação de rede, controles de segurança e uma base de infraestrutura para suportar futuras cargas de trabalho corporativas.

O projeto busca demonstrar competências práticas em implantação, configuração, administração e validação de recursos de rede em ambiente cloud.

**EN**

Design and deploy Veltrix Group's initial network infrastructure in Microsoft Azure, establishing network segmentation, security controls, and an infrastructure foundation to support future enterprise workloads.

The project demonstrates practical skills in deploying, configuring, administering, and validating cloud networking resources.

---

## 2. Arquitetura implantada / Deployed Architecture

### 2.1 Recursos / Resources

| Recurso / Resource | Nome / Name | Configuração / Configuration |
|---|---|---|
| Grupo de Recursos / Resource Group | `rg-veltrix-network-br` | Brazil South |
| Rede Virtual / Virtual Network | `vnet-veltrix-br-prod-01` | `10.20.0.0/16` |
| Sub-rede de Workloads / Workload Subnet | `snet-veltrix-workload-br` | `10.20.10.0/24` |
| Sub-rede de Gerenciamento / Management Subnet | `snet-veltrix-management-br` | `10.20.20.0/24` |
| NSG de Workloads / Workload NSG | `nsg-veltrix-workload-br` | Associado à sub-rede Workload / Associated with Workload subnet |
| NSG de Gerenciamento / Management NSG | `nsg-veltrix-management-br` | Associado à sub-rede Management / Associated with Management subnet |

### 2.2 Segmentação de rede / Network Segmentation

**PT-BR**

A rede virtual utiliza o espaço privado IPv4 `10.20.0.0/16`, dividido inicialmente em duas sub-redes:

- **Workload:** destinada à hospedagem de aplicações e serviços corporativos.
- **Management:** destinada a futuras operações administrativas e de gerenciamento da infraestrutura.

Cada sub-rede possui um Network Security Group independente.

**EN**

The virtual network uses the private IPv4 address space `10.20.0.0/16`, initially divided into two subnets:

- **Workload:** intended to host enterprise applications and services.
- **Management:** intended for future infrastructure administration and management operations.

Each subnet has an independent Network Security Group.


### 2.3 Diagrama da arquitetura / Architecture Diagram

**PT-BR**

Diagrama da infraestrutura de rede implantada no Microsoft Azure para a Veltrix Group.

**EN**

Network infrastructure diagram deployed in Microsoft Azure for Veltrix Group.

```mermaid
flowchart TB
    subgraph AZ["Microsoft Azure — Brazil South"]
        subgraph VNET["vnet-veltrix-br-prod-01 | 10.20.0.0/16"]
            subgraph WORK["Workload | 10.20.10.0/24"]
                WNSG["nsg-veltrix-workload-br"]
                W["Workloads<br/>Not deployed"]
            end

            subgraph MGMT["Management | 10.20.20.0/24"]
                MNSG["nsg-veltrix-management-br"]
                M["Management resources<br/>Not deployed"]
            end
        end
    end

    WORK -->|"Deny — Priority 100"| MGMT
    MGMT -->|"Default AllowVnetInBound — Priority 65000"| WORK

    classDef security fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef pending fill:#f3f4f6,stroke:#6b7280,color:#374151
    class WNSG,MNSG security
    class W,M pending
```

**Observação / Note:**

As setas representam as políticas configuradas, não testes de conectividade realizados. Os workloads ainda não foram implantados.

The arrows represent configured policies, not completed connectivity tests. Workloads have not yet been deployed.

---

## 3. Configuração de segurança / Security Configuration

### 3.1 Network Security Groups

**PT-BR**

Foram implantados dois Network Security Groups (NSGs), cada um associado à sua respectiva sub-rede.

As regras padrão de entrada e saída do Azure foram inspecionadas.

**Regras padrão de entrada / Default inbound rules:**

- `AllowVnetInBound`
- `AllowAzureLoadBalancerInBound`
- `DenyAllInBound`

**Regras padrão de saída / Default outbound rules:**

- `AllowVnetOutBound`
- `AllowInternetOutBound`
- `DenyAllOutBound`

**EN**

Two Network Security Groups (NSGs) were deployed, each associated with its respective subnet.

Azure default inbound and outbound security rules were inspected and verified.

### 3.2 Regras personalizadas / Custom Security Rules

**PT-BR**

Foi implementada uma regra personalizada no NSG de Management para bloquear o tráfego de entrada originado da sub-rede Workload.

| Propriedade | Valor |
|---|---|
| NSG | `nsg-veltrix-management-br` |
| Nome da regra | `Deny-Workload-To-Management` |
| Prioridade | `100` |
| Origem | `10.20.10.0/24` |
| Intervalo de porta de origem | `*` |
| Destino | Qualquer |
| Intervalo de porta de destino | `*` |
| Protocolo | Qualquer |
| Ação | Negar |

A regra possui prioridade superior às regras padrão do Azure, pois utiliza um número de prioridade menor.

Com isso, o tráfego correspondente originado da sub-rede Workload é bloqueado ao chegar à sub-rede Management.

**EN**

A custom security rule was implemented in the Management NSG to block inbound traffic originating from the Workload subnet.

| Property | Value |
|---|---|
| NSG | `nsg-veltrix-management-br` |
| Rule name | `Deny-Workload-To-Management` |
| Priority | `100` |
| Source | `10.20.10.0/24` |
| Source port range | `*` |
| Destination | Any |
| Destination port range | `*` |
| Protocol | Any |
| Action | Deny |

The rule has higher precedence than Azure default rules because it uses a lower priority number.

Consequently, matching traffic originating from the Workload subnet is denied when it reaches the Management subnet.

### 3.3 Comportamento esperado / Expected Behavior

**PT-BR**

A configuração estabelece uma restrição de comunicação iniciada pela sub-rede Workload em direção à sub-rede Management.

A comunicação iniciada pela sub-rede Management em direção à Workload permanece sujeita às regras do NSG de destino.

Os NSGs são stateful, permitindo o tráfego de resposta de conexões autorizadas sem exigir uma regra independente para o retorno.

**EN**

The configuration establishes a communication restriction for traffic initiated from the Workload subnet toward the Management subnet.

Communication initiated from the Management subnet toward Workload remains subject to the destination NSG rules.

NSGs are stateful, allowing return traffic for permitted connections without requiring a separate rule for the response traffic.

---

## 4. Decisões de arquitetura / Architecture Decisions

**PT-BR**

- Utilização de endereçamento IPv4 privado.
- Separação entre sub-redes de Workload e Management.
- Aplicação de NSGs independentes em cada sub-rede.
- Implementação de restrição explícita de tráfego entre segmentos.
- Utilização de prioridade personalizada para sobrepor a regra padrão de permissão de tráfego da Virtual Network.
- Ausência de recursos com exposição pública nesta etapa.
- Priorização de uma arquitetura inicial simples, segmentada e com atenção aos custos.

**EN**

- Use of private IPv4 addressing.
- Separation of Workload and Management subnets.
- Independent NSGs assigned to each subnet.
- Implementation of explicit traffic restrictions between network segments.
- Use of custom rule priority to override the default Virtual Network traffic allowance.
- No publicly exposed resources at this stage.
- Focus on a simple, segmented, and cost-conscious initial architecture.

---

## 5. Validação técnica / Technical Validation

**PT-BR**

As seguintes verificações foram realizadas:

- Criação da Virtual Network.
- Conferência do espaço de endereçamento `10.20.0.0/16`.
- Verificação das duas sub-redes e seus respectivos intervalos IPv4.
- Criação dos dois Network Security Groups.
- Verificação das associações entre NSGs e sub-redes.
- Inspeção das regras padrão de entrada e saída.
- Verificação das prioridades e ações das regras padrão de entrada.
- Criação e confirmação da regra personalizada `Deny-Workload-To-Management`.

**EN**

The following checks were performed:

- Virtual Network deployment.
- Verification of the `10.20.0.0/16` address space.
- Verification of both subnets and their respective IPv4 ranges.
- Deployment of both Network Security Groups.
- Verification of NSG-to-subnet associations.
- Inspection of default inbound and outbound security rules.
- Verification of default inbound rule priorities and actions.
- Creation and confirmation of the custom `Deny-Workload-To-Management` rule.

---

## 6. Limitações atuais / Current Limitations

**PT-BR**

- Nenhuma máquina virtual ou carga de trabalho foi implantada.
- Não foram realizados testes reais de conectividade entre endpoints.
- O comportamento efetivo da regra personalizada ainda não foi validado com tráfego real.
- Não foram implementadas permissões administrativas específicas entre os segmentos.
- Não foram implantados serviços de VPN, gateways ou recursos de conectividade avançada.

**EN**

- No virtual machines or workloads have been deployed.
- No real endpoint-to-endpoint connectivity tests have been performed.
- The effective behavior of the custom security rule has not yet been validated using real traffic.
- No specific administrative access permissions have been implemented between the network segments.
- No VPN services, gateways, or advanced connectivity resources have been deployed.

---

## 7. Próximas etapas / Next Steps

**PT-BR**

- Organizar e manter as evidências visuais da implantação.
- Avaliar controles adicionais de segurança conforme os requisitos das futuras cargas de trabalho.
- Planejar testes práticos de conectividade e filtragem de tráfego.
- Avaliar a implementação de permissões administrativas específicas.
- Atualizar a documentação conforme novas funcionalidades forem implantadas.

**EN**

- Organize and maintain visual deployment evidence.
- Evaluate additional security controls based on future workload requirements.
- Plan practical connectivity and traffic-filtering tests.
- Evaluate the implementation of specific administrative permissions.
- Update the documentation as new capabilities are deployed.

---

## 8. Evidências / Evidence

As evidências visuais da implantação e das configurações estão organizadas no diretório `evidence/`.

Deployment and configuration screenshots are organized in the `evidence/` directory.

