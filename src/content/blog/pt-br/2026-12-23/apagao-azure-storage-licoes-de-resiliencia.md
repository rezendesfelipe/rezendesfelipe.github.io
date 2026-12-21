---
title: "O apagão do Azure Storage de 13/12: o que muda no seu desenho de resiliência"
description: "O que a Microsoft confirmou sobre a queda do Azure Storage e do DNS em West Europe, por que zona e região pareada não bastaram e o que revisar na sua arquitetura."
pubDate: 2026-12-23
heroImage: ../../../../assets/blog/apagao-azure-storage-resiliencia.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["azure", "resiliencia", "disaster-recovery", "azure-storage", "sre", "well-architected", "incidentes"]
readingTime: "12 min"
translationKey: azure-storage-outage-resilience
lang: "pt"
draft: false
---

> **TL;DR**
> - No domingo, 13/12/2026, às 17:20 UTC (14:20 em Brasília), parte da infraestrutura do Azure Storage parou de servir dados em várias regiões públicas. Às 04:30 UTC de 14/12, mais de 99,9% dos dados já estavam acessíveis de novo; a recuperação total veio às 11:55 UTC. Foram mais de 11 horas de impacto amplo e 18 horas e 35 minutos até o último servidor voltar.
> - Causa preliminar, segundo a Microsoft: um defeito latente no Host Agent, o processo que cuida da saúde de cada servidor, disparado por um scan de segurança interno e autorizado. Sem ataque, sem perda de dados.
> - Contagens independentes na página de status chegaram a 58 regiões com alerta em Storage, incluindo pares inteiros como West Europe e North Europe. Redundância física não protege contra uma falha de software comum a todas as cópias.
> - No dia seguinte, o DNS do Azure em West Europe falhou por cinco horas e afetou Entra ID, identidades gerenciadas e Front Door. Seu app pode estar em outra região e ainda depender disso.
> - O que fazer: alertas do Service Health, inventário de dependências escondidas (Key Vault, identidade, DNS, registry, pipeline), retry com tempo limite, leitura na secundária com RA-GZRS e um failover que você já testou.

---

> **Como ler este artigo.** Os fatos vêm do relatório preliminar (PIR) publicado pela Microsoft no [histórico de status do Azure](https://azure.status.microsoft/en-us/status/history/) e de documentação oficial. Números que não são da Microsoft aparecem com a fonte e a ressalva. Quando a ideia é minha, e não da fonte, eu marco como **leitura minha**. O código é simplificado para explicar o desenho: adapte nomes, versões e permissões ao seu ambiente e teste em dev antes. Fatos conferidos em 21/12/2026. A revisão final da Microsoft ainda não saiu.

---

## O que aconteceu

O incidente tem o tracking ID **YG6T-SK8**. A linha do tempo abaixo é a do PIR preliminar, em UTC.

| Horário (UTC) | O que a Microsoft relatou |
|---|---|
| 13/12, 17:20 | Começa o impacto: nós de storage falham em várias regiões. |
| 17:25 a 17:31 | Primeiro alerta e acionamento do plantão de storage. |
| 18:25 | Termina o scan de segurança interno que disparou o defeito. |
| 18:43 a 19:20 | Deploys de storage pausados em todas as regiões, depois em todos os sistemas de deploy padrão. |
| 19:15 | Identificado o mecanismo suspeito no Host Agent. |
| 20:11 | Procedimento de recuperação validado em alguns servidores. |
| 23:46 | Cerca de um terço dos nós recuperados; automação ampliada. |
| 14/12, 02:28 | Cerca de 97,8% dos nós recuperados. |
| 04:30 | Mais de 99,9% dos dados indisponíveis voltam a ser acessíveis. |
| 11:55 | 100% do storage afetado disponível. |

### A causa, nas palavras do relatório

O Host Agent decide se um servidor está saudável. Um defeito latente fez o agente parar em parte dos servidores. Por desenho, a plataforma tira do ar um servidor cujo agente morreu, até confirmar que ele está saudável, para não servir dados de uma máquina em que o control plane não confia mais. O gatilho foi um scan de segurança interno e autorizado, que terminou por volta das 18:25. A Microsoft diz que não encontrou atividade maliciosa e que a durabilidade dos dados não esteve em risco.

A recuperação foi feita em lotes controlados, para não derrubar mais cópias de dados ao mesmo tempo. O próprio relatório reconhece que escalar essa recuperação levou mais tempo do que deveria.

### Quem sentiu

O PIR cita Azure SQL Database, Virtual Machines, Cosmos DB, Key Vault e Microsoft Fabric, "entre outros". Coberturas como a da [Cyber Security News](https://cybersecuritynews.com/microsoft-scan-triggered-azure-outage/) também listam o AKS. Uma [análise publicada no dia 14](https://vonng.com/en/cloud/azure-failure/) registrou o Azure DevOps reportando Artifacts degradado em todas as geografias às 19:12 UTC e VMs existentes presas na tela de boot.

Fora do Azure, a companhia aérea IndiGo cancelou mais de 250 voos, segundo a [Digital Trends](https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/). Outras fontes ligam o problema a um fornecedor de sistemas da empresa, e a Microsoft não comentou o caso. Trate essa ligação como reportada, não confirmada.

### Quantas regiões

A Microsoft fala apenas em "várias regiões". Os números que circulam são contagens de terceiros feitas a partir da página de status:

- [P.K. Sharma](https://www.pk-sharma.com/briefing/azure-storage-outage-58-regions-38-paired-regions-also-flagged) contou 58 regiões com Storage Accounts em "Warning" às 22:15 UTC de 13/12. Em 38 delas, a região pareada tinha a mesma marca. O feed RSS da Microsoft, 15 minutos depois, listava só 37 regiões.
- A [análise do dia 14](https://vonng.com/en/cloud/azure-failure/) chegou ao mesmo 58, de 64 regiões públicas, e destacou West Europe e North Europe, um par clássico de recuperação de desastre, com alerta ao mesmo tempo.

A ressalva importa: "Warning" não diz quanto de cada região foi afetado nem que a sua conta caiu. O lugar certo para saber isso é o Service Health das suas assinaturas.

### A mesma semana, mais dois incidentes

- **DNS em West Europe (JR7S-M18), 14/12, 10:55 a 16:00 UTC.** Nós do resolvedor de DNS do Azure ficaram instáveis e derrubaram consultas, inclusive de zonas de Private DNS. Entre os serviços afetados, a Microsoft lista Entra ID, identidades gerenciadas, Front Door, Databricks e Microsoft Graph. Parte dos serviços dependentes fez failover para North Europe às 11:52. A Microsoft 365 atribuiu o problema de Teams, SharePoint e OneDrive na mesma janela a roteamento do Front Door em West Europe.
- **Login da Microsoft 365, 17/12.** Relatos de prompts de login repetidos e erros HTTP 503, segundo o [resumo semanal de Ajit Singh](https://singhajit.com/dev-weekly/2026/dec-14-20/azure-outage-node-json-parse-kubernetes-138/), que cita TechCrunch e Anadolu.

### O que ainda não se sabe

- Que parte do scan fez o Host Agent parar.
- A lista oficial de regiões e o percentual de contas afetadas em cada uma.
- Se a correção permanente, prevista até abril de 2027, muda o comportamento de "tirar o servidor do ar" quando o agente falha.
- Os fatores adicionais do incidente de DNS, que a Microsoft diz ainda estar investigando.

## Por que zona e região pareada não bastaram

Quase todo desenho de resiliência em nuvem parte de uma premissa: falhas são independentes. Um disco queima, um rack perde energia, um datacenter alaga. Para isso existem três cópias locais, três zonas de disponibilidade e uma região pareada a centenas de quilômetros.

O incidente de 13/12 quebrou essa premissa. O defeito estava no **software** que roda em todos os servidores, em todas as regiões. Quando o gatilho chegou, todas as cópias estavam sujeitas ao mesmo erro ao mesmo tempo. É o que a engenharia de confiabilidade chama de **falha de modo comum**.

Não é a primeira vez. Em outubro de 2025, uma condição de corrida na automação de DNS do DynamoDB deixou vazio o registro do endpoint regional em us-east-1, e a falha se espalhou para EC2, Lambda e Fargate. O [resumo oficial da AWS](https://aws.amazon.com/message/101925/) descreve o mesmo padrão: um componente compartilhado e automatizado, um defeito latente e um efeito cascata.

A conta de quem paga também é conhecida. Na [Annual Outage Analysis 2026](https://www.businesswire.com/news/home/20260513289344/en/Uptime-Announces-Annual-Outage-Analysis-Report-2026) do Uptime Institute, 57% dos respondentes disseram que o último incidente grave custou mais de US$ 100 mil, e 1 em cada 5 passou de US$ 1 milhão. Em nove anos de acompanhamento, cerca de dois terços das quedas públicas vieram de provedores terceiros: nuvem, internet, telecom e colocation.

**Leitura minha:** zonas e regiões continuam valendo a pena. Elas resolvem a maioria das falhas, que são físicas e locais. O que muda é a expectativa. Um RA-GZRS não é garantia contra um bug de plataforma, e o seu plano precisa dizer o que acontece quando as duas pontas do par estão ruins.

## As dependências que você não desenhou

O incidente de storage derrubou serviços que ninguém chama de "storage". O de DNS derrubou identidade em uma região onde o seu app talvez nem rode. Em um ambiente Azure típico, a cadeia é mais ou menos esta:

| Dependência | Por que ela depende do que caiu | O que costuma quebrar |
|---|---|---|
| Discos de VM e AKS | Managed disks ficam no Azure Storage | VM que não sobe, pod preso em `ContainerCreating` |
| Key Vault | Aparece entre os serviços afetados no PIR | App que busca segredo a cada requisição para de responder |
| Identidade gerenciada e Entra ID | Resolução de nomes e emissão de token | `ManagedIdentityCredential` falhando, 401 em cascata |
| Private DNS zones | Resolvedor regional do Azure | Private endpoints que "somem" para a aplicação |
| Container Registry | Camadas de imagem ficam em storage | Rollout e autoscaling sem conseguir puxar imagem |
| Azure DevOps e Artifacts | Também rodam sobre a plataforma | Você não consegue publicar a correção durante o incidente |

A última linha é a que mais me preocupa em clientes. **Leitura minha:** se o seu único caminho para colocar uma mudança em produção depende do mesmo provedor que está fora, você não tem caminho de mudança durante o incidente. Vale ter um runbook de emergência que funcione sem o pipeline principal.

## O que fazer agora

### 1. Descubra se você foi afetado

Abra **Service Health > Health history** nas suas assinaturas e procure por YG6T-SK8 e JR7S-M18. Para várias assinaturas, uma consulta no Azure Resource Graph ajuda. Ela parte dos [exemplos oficiais](https://learn.microsoft.com/en-us/azure/service-health/resource-graph-samples), trocando o filtro de status ativo pelo tracking ID:

```kusto
ServiceHealthResources
| where type =~ 'Microsoft.ResourceHealth/events'
| extend trackingId = tostring(properties.TrackingId),
         title = tostring(properties.Title),
         status = tostring(properties.Status)
| where trackingId in ('YG6T-SK8', 'JR7S-M18')
| project subscriptionId, trackingId, title, status
```

Se a consulta voltar vazia, confirme no portal antes de concluir que não houve impacto. Com os horários na mão, cruze com seus logs e anote o tempo real de indisponibilidade de cada sistema. Esse número vale para o pedido de crédito de SLA e para a próxima conversa sobre orçamento de resiliência.

### 2. Tenha alerta de Service Health em toda assinatura

O PIR recomenda isso aos clientes. Em Bicep, um alerta de log de atividade para incidentes de serviço fica assim (o action group já existe e manda para o seu canal de plantão):

```bicep
param actionGroupId string

resource alertaServiceHealth 'Microsoft.Insights/activityLogAlerts@2020-10-01' = {
  name: 'alerta-service-health-incidentes'
  location: 'Global'
  properties: {
    enabled: true
    scopes: [
      subscription().id
    ]
    condition: {
      allOf: [
        {
          field: 'category'
          equals: 'ServiceHealth'
        }
        {
          field: 'properties.incidentType'
          equals: 'Incident'
        }
      ]
    }
    actions: {
      actionGroups: [
        {
          actionGroupId: actionGroupId
        }
      ]
    }
  }
}
```

Em escala, aplique por Azure Policy com `deployIfNotExists` no management group, para que assinatura nova já nasça com o alerta.

### 3. Faça o inventário de redundância

Quantas contas de storage você tem em LRS, em uma região só, guardando algo que o negócio chama de crítico?

```kusto
Resources
| where type =~ 'microsoft.storage/storageaccounts'
| extend sku = tostring(sku.name)
| summarize contas = count() by location, sku
| order by contas desc
```

Cruze o resultado com a lista de sistemas críticos. A [orientação de recuperação de desastre do Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance) recomenda RA-GZRS para máxima disponibilidade e durabilidade.

### 4. Leia da secundária quando a primária falhar

Com RA-GRS ou RA-GZRS, a conta tem um endpoint secundário só de leitura, com o sufixo `-secondary` no nome. O script abaixo tenta ler um blob da primária com retry e espera crescente e, se ela não responder, lê da secundária. Ele usa o Azure CLI com `--auth-mode login`, então a identidade que roda o script precisa do papel Storage Blob Data Reader na conta.

```bash
#!/usr/bin/env bash
# Lê um blob da primária e, se ela falhar, da secundária (RA-GRS ou RA-GZRS)
set -euo pipefail

CONTA="minhaconta"
CONTAINER="config"
BLOB="app.json"
DESTINO="./app.json"

# Endpoints montados pela convenção de nomes, sem consultar o ARM:
# durante um incidente, o control plane também pode estar lento
PRIMARIO="https://${CONTA}.blob.core.windows.net/"
SECUNDARIO="https://${CONTA}-secondary.blob.core.windows.net/"

baixar() {
  local endpoint="$1"
  local espera=1
  local tentativa
  for tentativa in 1 2 3 4 5; do
    if az storage blob download \
        --blob-endpoint "$endpoint" \
        --container-name "$CONTAINER" \
        --name "$BLOB" \
        --file "$DESTINO" \
        --auth-mode login \
        --timeout 30 \
        --only-show-errors > /dev/null; then
      return 0
    fi
    echo "Tentativa ${tentativa} falhou em ${endpoint}; nova tentativa em ${espera}s" >&2
    sleep "$espera"
    espera=$(( espera * 2 > 30 ? 30 : espera * 2 ))
  done
  return 1
}

if baixar "$PRIMARIO"; then
  echo "Lido da primária"
elif baixar "$SECUNDARIO"; then
  echo "Primária indisponível: lido da secundária (o dado pode estar atrasado)" >&2
else
  echo "Primária e secundária indisponíveis" >&2
  exit 1
fi
```

Três cuidados. A secundária é atualizada de forma assíncrona, então quem consome o arquivo precisa aceitar dados um pouco atrasados. Escrita continua indisponível até a primária voltar ou até um failover. E o `--auth-mode login` depende de um token do Entra ID: se a identidade também estiver com problema, como no incidente de DNS do dia 14, o script falha nas duas pontas. Para rotinas críticas, rode com identidade gerenciada a partir de um ambiente que você saiba que continua de pé.

### 5. Teste o failover antes de precisar dele

A documentação da Microsoft é explícita: **não conte com o failover gerenciado pela Microsoft** e use o failover gerenciado pelo cliente para desenvolver e testar seu plano. Antes de qualquer failover não planejado, olhe o Last Sync Time, porque tudo que foi escrito depois dele pode se perder:

```bash
az storage account show \
  --name minhaconta \
  --resource-group rg-dados-prod \
  --expand geoReplicationStats \
  --query geoReplicationStats.lastSyncTime -o tsv
```

```bash
# Failover não planejado: aceite a perda do que foi escrito depois do Last Sync Time
az storage account failover \
  --name minhaconta \
  --resource-group rg-dados-prod
```

Depois de um failover não planejado, a conta vira LRS na nova região e a cópia antiga é apagada. Reativar a geo-redundância é manual e tem custo. No dia 13, havia mais um problema: segundo P.K. Sharma, as primeiras mensagens da Microsoft avisavam que algumas regiões secundárias também estavam com problema e que o failover poderia não melhorar a disponibilidade. **Leitura minha:** o seu runbook precisa de um passo "conferir a saúde da região de destino" antes do botão de failover.

### 6. Corte as dependências síncronas de identidade e segredo

- Busque segredos do Key Vault na inicialização e mantenha em cache com renovação periódica. Se a renovação falhar, continue com o valor atual e gere alerta, em vez de derrubar a aplicação.
- Reutilize as instâncias de credencial do Azure Identity. Elas guardam o token em memória, o que dá algum fôlego quando o Entra ID está lento.
- Para imagens de contêiner, considere geo-replicação do Container Registry (tier Premium) e deixe as imagens base já presentes nos nós.

### 7. Ensaie um apagão sem atacante

Faça um exercício de mesa com o cenário real: storage indisponível em várias regiões por 11 horas, sem incidente de segurança envolvido. Perguntas que valem a hora da reunião:

- Quem decide o failover, e com qual informação?
- Como você comunica clientes se o seu status page também roda no Azure?
- Como você publica uma correção se o pipeline estiver fora?
- Qual sistema pode ficar só leitura, e qual precisa de escrita a qualquer custo?

Ferramentas como o [Azure Chaos Studio](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview) ajudam a sair do papel e testar falhas de forma controlada.

## Alternativas, prós e contras

| Opção | Prós | Contras | Impacto |
|---|---|---|---|
| ZRS na região principal | Síncrono, sem perda de dados em falha de zona. Custo moderado. | Não protege contra falha regional nem contra defeito de plataforma. | Baixo esforço. Bom padrão para quase tudo. |
| RA-GZRS com leitura na secundária | Leitura continua em falha regional. Failover sob seu controle. | Replicação assíncrona, com perda possível. Escrita parada até o failover. Os dois lados podem cair juntos, como no dia 13. | Médio. Exige código ciente da secundária e failover testado. |
| Ativo-ativo em duas regiões | Menor tempo de recuperação. Sem "botão" de failover. | Custo dobrado ou maior. Consistência de dados vira problema de arquitetura. | Alto. Faz sentido para sistemas em que horas de queda custam caro. |
| Saída para outra nuvem ou para infraestrutura própria | Única proteção real contra falha de modo comum de um provedor. | Duas plataformas para operar, identidade e rede duplicadas, risco de nenhuma das duas ficar bem feita. | Muito alto. Comece pelo mínimo: backup legível fora do Azure e uma página estática de contingência. |
| Aceitar o risco e documentar | Sem custo novo. Decisão consciente. | O negócio precisa concordar com horas de indisponibilidade. | Baixo, desde que a decisão esteja escrita e aprovada. |

**Leitura minha:** para a maioria das empresas que eu atendo, a resposta não é multicloud. É ZRS por padrão, RA-GZRS onde o dado é crítico, dependências de identidade e segredo tratadas, um failover ensaiado e uma rota mínima fora do provedor para backup e comunicação.

## Fechando

O apagão de 13/12 não foi um ataque nem um desastre físico. Foi um defeito de software exposto por uma rotina interna, replicado pela própria homogeneidade da plataforma. Se eu tivesse que escolher três ações para esta semana, seriam: conferir no Service Health quanto tempo cada sistema seu ficou fora, criar o alerta de Service Health em todas as assinaturas e marcar o primeiro teste de failover de storage antes do fim de janeiro.

## Perguntas frequentes

**A Microsoft perdeu dados?**
Segundo o PIR preliminar, não. A durabilidade não esteve em risco, e requisições que falharam podiam ser repetidas depois que os servidores voltaram.

**Foi ataque hacker?**
Não, segundo a Microsoft. O gatilho foi um scan de segurança interno e autorizado que encontrou um defeito no Host Agent. A empresa diz não ter achado atividade maliciosa nem acesso não autorizado.

**Tenho direito a crédito de SLA?**
Depende do serviço, da sua configuração e do tempo de indisponibilidade medido. Levante o impacto no Service Health e nos seus logs e abra a solicitação pelo suporte dentro do prazo previsto nos termos de SLA do serviço.

**GZRS teria me salvado?**
Não necessariamente. Contagens de terceiros na página de status mostram dezenas de pares de regiões com alerta ao mesmo tempo. Com RA-GZRS, a leitura na secundária pode ajudar se a secundária estiver saudável. O failover só ajuda se a região de destino estiver bem.

**Isso muda algo para quem está no Brasil?**
O impacto começou às 14:20 de domingo em Brasília e se estendeu pela madrugada de segunda. Não encontrei confirmação oficial sobre Brazil South. Verifique no Service Health das suas assinaturas.

## Referências

- Microsoft, [Azure status history](https://azure.status.microsoft/en-us/status/history/) (PIR preliminar YG6T-SK8 e incidente JR7S-M18)
- Microsoft Learn, [Azure storage disaster recovery planning and failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance)
- Microsoft Learn, [Resource Graph sample queries for Azure Service Health](https://learn.microsoft.com/en-us/azure/service-health/resource-graph-samples)
- Microsoft Learn, [Azure Chaos Studio](https://learn.microsoft.com/en-us/azure/chaos-studio/chaos-studio-overview)
- AWS, [Summary of the Amazon DynamoDB Service Disruption in the Northern Virginia (US-EAST-1) Region](https://aws.amazon.com/message/101925/)
- Uptime Institute, [Annual Outage Analysis Report 2026](https://www.businesswire.com/news/home/20260513289344/en/Uptime-Announces-Annual-Outage-Analysis-Report-2026)
- Cyber Security News, [Microsoft's Own Security Scan Triggered Major Azure Outage Across Multiple Regions](https://cybersecuritynews.com/microsoft-scan-triggered-azure-outage/)
- P.K. Sharma, [Azure storage outage mitigated: what Microsoft says happened](https://www.pk-sharma.com/briefing/azure-storage-outage-58-regions-38-paired-regions-also-flagged)
- Vonng, [Microsoft Azure Global Outage: Storage Host Agent Crash Hits 90% of Regions](https://vonng.com/en/cloud/azure-failure/)
- Digital Trends, [Microsoft's Azure cloud stumbled across six continents overnight](https://www.digitaltrends.com/computing/microsoft-azure-down-impacting-over-250-flights-and-multiple-services-in-over-37-regions/)
- Ajit Singh, [Dev Weekly Dec 14-20, 2026](https://singhajit.com/dev-weekly/2026/dec-14-20/azure-outage-node-json-parse-kubernetes-138/)
