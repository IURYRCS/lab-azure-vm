# Lab Azure — Máquinas Virtuais

Este repositório documenta minha experiência prática criando e gerenciando **Máquinas Virtuais no Microsoft Azure** durante o lab da Digital Innovation One (DIO).

## Objetivo

Consolidar os conhecimentos sobre o serviço **Azure Virtual Machines**, exercitando o fluxo completo de provisionamento, acesso, gerenciamento e remoção de uma VM diretamente pelo Portal do Azure.

## Conceitos Aplicados

- **Máquina Virtual (VM)** — serviço de computação IaaS que fornece um servidor completo (CPU, memória, disco, rede) sob demanda.
- **Grupo de Recursos (Resource Group)** — contêiner lógico que agrupa recursos relacionados para facilitar gerenciamento, controle de acesso e cobrança.
- **Região** — localização física do datacenter onde o recurso será implantado; impacta latência, custo e conformidade.
- **Imagem** — modelo pré-configurado do sistema operacional (ex.: Windows Server 2022, Ubuntu).
- **Tamanho (SKU)** — define a capacidade da VM (vCPUs, memória, IOPS). Escolhido com base no workload esperado.
- **Rede Virtual (VNet) e NSG** — isolamento de rede e regras de firewall para controle de tráfego de entrada e saída.
- **Disco gerenciado** — armazenamento persistente (SSD Premium, SSD Standard ou HDD Standard) para o sistema operacional e dados.

## Passo a Passo Realizado

### 1. Criação do Grupo de Recursos
- Portal do Azure → **Grupos de recursos** → **Criar**
- Nome: `rg-lab-dio`
- Região: `Brazil South`

### 2. Criação da Máquina Virtual
- Portal do Azure → **Máquinas virtuais** → **Criar** → **Máquina virtual do Azure**
- **Assinatura:** assinatura ativa da conta
- **Grupo de recursos:** `rg-lab-dio`
- **Nome da VM:** `vm-lab-dio`
- **Região:** `Brazil South`
- **Opções de disponibilidade:** Nenhuma redundância necessária
- **Imagem:** `Windows Server 2022 Datacenter: Azure Edition - Gen2`
- **Tamanho:** `Standard_B2s` (2 vCPUs, 4 GiB de memória — adequado para laboratório)
- **Usuário administrador:** `azureuser`
- **Portas de entrada:** `RDP (3389)` habilitada

### 3. Configuração de Disco e Rede
- **Tipo de disco do SO:** SSD Standard
- **Rede virtual:** criada automaticamente junto com a VM
- **IP público:** atribuído dinamicamente para permitir conexão via RDP

### 4. Revisão e Criação
- Validação dos parâmetros na aba **Revisar + Criar**
- Confirmação e aguardo da conclusão da implantação (~2–5 minutos)

### 5. Conexão à VM
- No recurso da VM → **Conectar** → **RDP**
- Download do arquivo `.rdp`
- Conexão com as credenciais do usuário administrador criado

### 6. Operações de Gerenciamento Praticadas
- **Iniciar**, **parar (desalocar)** e **reiniciar** a VM pelo portal
- Visualização de **métricas básicas** (CPU, rede, disco) na aba de monitoramento
- Consulta do **IP público** e **tamanho** da VM
- **Redimensionamento** da VM para outro SKU

### 7. Limpeza dos Recursos
- Exclusão do **Grupo de Recursos** `rg-lab-dio` para remover todos os recursos criados de uma só vez, evitando custos inesperados

## Principais Aprendizados

- A importância de **parar (desalocar)** uma VM quando não está em uso — a cobrança de computação só pausa quando a VM está no estado *Stopped (Deallocated)*.
- Excluir pelo **Grupo de Recursos** é a forma mais segura de limpar o ambiente de laboratório.
- A escolha do **tamanho (SKU)** impacta diretamente o custo — tamanhos da série `B` (burstable) são ideais para cargas leves e laboratórios.
- Os **conceitos vistos nas aulas teóricas** (elasticidade, modelo de consumo, alta disponibilidade, SLA) se materializam no portal durante a criação da VM.

## Estrutura do Repositório

```
lab-azure-vm/
├── README.md
└── images/   # capturas de tela do processo (opcional)
```

## Referências

- [Início Rápido: Criar uma VM Windows no Portal do Azure](https://learn.microsoft.com/pt-br/azure/virtual-machines/windows/quick-create-portal)
- Aulas da trilha de **Introdução à Computação em Nuvem com Microsoft Azure** — Digital Innovation One

---

**Autor:** Iury Rodrigues Correia de Siqueira — [@IURYRCS](https://github.com/IURYRCS)
