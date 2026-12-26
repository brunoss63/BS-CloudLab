# Projeto 01 — Fundação de Infraestrutura no Azure
# Project 01 — Azure Infrastructure Foundation

**Portfólio / Portfolio:** BS CloudLab  
**Organização / Organization:** Veltrix Group (empresa fictícia / fictional enterprise)  
**Plataforma / Platform:** Microsoft Azure  
**Região / Region:** Brazil South  
**Status:** Infraestrutura implantada — validação em andamento / Infrastructure deployed — validation in progress

---

## 1. Objetivo / Objective

**PT-BR**

Projetar e implementar a infraestrutura de rede inicial da Veltrix Group no Microsoft Azure, estabelecendo segmentação de rede e controles básicos de segurança para suportar futuras cargas de trabalho corporativas.

**EN**

Design and deploy Veltrix Group's initial network infrastructure in Microsoft Azure, establishing network segmentation and baseline security controls to support future enterprise workloads.

## 2. Arquitetura implantada / Deployed Architecture

| Recurso / Resource | Nome / Name | Configuração / Configuration |
|---|---|---|
| Grupo de Recursos / Resource Group | `rg-veltrix-network-br` | Brazil South |
| Rede Virtual / Virtual Network | `vnet-veltrix-br-prod-01` | `10.20.0.0/16` |
| Sub-rede de Workloads / Workload Subnet | `snet-veltrix-workload-br` | `10.20.10.0/24` |
| Sub-rede de Gerenciamento / Management Subnet | `snet-veltrix-management-br` | `10.20.20.0/24` |
| NSG de Workloads / Workload NSG | `nsg-veltrix-workload-br` | Associado à sub-rede Workload / Associated with Workload subnet |
| NSG de Gerenciamento / Management NSG | `nsg-veltrix-management-br` | Associado à sub-rede Management / Associated with Management subnet |

## 3. Configuração de segurança / Security Configuration

**PT-BR**

Foram criados dois Network Security Groups (NSGs), cada um associado à sua respectiva sub-rede.

**Regras de entrada verificadas / Verified inbound rules:**
- `AllowVnetInBound`
- `AllowAzureLoadBalancerInBound`
- `DenyAllInBound`

**Regras de saída verificadas / Verified outbound rules:**
- `AllowVnetOutBound`
- `AllowInternetOutBound`
- `DenyAllOutBound`

Nenhuma regra de segurança personalizada foi configurada nesta etapa.

**EN**

Two Network Security Groups (NSGs) were deployed, each associated with its respective subnet.

The default inbound and outbound security rules were inspected and verified. No custom security rules have been configured at this stage.

## 4. Decisões de arquitetura / Architecture Decisions

**PT-BR**

- Separação entre sub-redes de workloads e gerenciamento.
- Utilização de endereçamento IPv4 privado.
- Aplicação de NSGs independentes em cada sub-rede.
- Manutenção das regras padrão de segurança do Azure durante a implantação inicial.
- Ausência de recursos com exposição pública nesta etapa.
- Priorização de uma arquitetura inicial simples, segmentada e com atenção aos custos.

**EN**

- Separation of workload and management subnets.
- Use of private IPv4 addressing.
- Independent NSGs assigned to each subnet.
- Retention of Azure default security rules during the initial deployment.
- No publicly exposed resources at this stage.
- Focus on a simple, segmented, and cost-conscious initial architecture.

## 5. Validação técnica / Technical Validation

**PT-BR**

Foram realizadas as seguintes verificações:

- Criação da Virtual Network.
- Conferência do espaço de endereçamento `10.20.0.0/16`.
- Verificação da existência das duas sub-redes.
- Criação dos dois Network Security Groups.
- Verificação das associações entre NSGs e sub-redes.
- Inspeção das regras padrão de entrada e saída.

**EN**

The following checks were performed:

- Virtual Network deployment.
- Verification of the `10.20.0.0/16` address space.
- Verification of both subnets.
- Deployment of both Network Security Groups.
- Verification of NSG-to-subnet associations.
- Inspection of default inbound and outbound security rules.

## 6. Limitações atuais / Current Limitations

**PT-BR**

- Nenhuma máquina virtual ou carga de trabalho foi implantada.
- Nenhuma regra NSG personalizada foi implementada.
- Testes de conectividade entre workloads ainda não foram realizados.
- O comportamento efetivo do tráfego ainda não foi validado com endpoints ativos.

**EN**

- No virtual machines or workloads have been deployed.
- No custom NSG rules have been implemented.
- Workload connectivity tests have not yet been performed.
- Effective traffic behavior has not yet been validated using active endpoints.

## 7. Próximas etapas / Next Steps

**PT-BR**

- Organizar evidências visuais da implantação.
- Avaliar e implementar controles adicionais de segurança conforme os requisitos das futuras cargas de trabalho.
- Planejar testes práticos de conectividade e filtragem de tráfego.
- Atualizar a documentação conforme novas funcionalidades forem implantadas.

**EN**

- Organize visual deployment evidence.
- Evaluate and implement additional security controls based on future workload requirements.
- Plan practical connectivity and traffic-filtering tests.
- Update the documentation as new capabilities are deployed.
