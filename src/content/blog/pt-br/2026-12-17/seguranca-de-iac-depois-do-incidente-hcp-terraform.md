---
title: "Segurança de IaC depois do incidente no HCP Terraform: o que muda no seu pipeline"
description: "O que se sabe do incidente no HCP Terraform, por que o control plane de IaC é um sistema tier zero e as defesas práticas para state, credenciais, supply chain e políticas."
pubDate: 2026-12-17
heroImage: ../../../../assets/blog/seguranca-iac-hcp-terraform.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["terraform", "opentofu", "iac", "devsecops", "supply-chain", "oidc", "tfstate", "policy-as-code", "azure"]
readingTime: "14 min"
translationKey: iac-security-hcp-terraform
lang: "pt"
draft: false
---

> **TL;DR**
> - Entre 5 e 15 de dezembro de 2026, a HashiCorp tratou um ataque aos seus sistemas de CI e, depois, um acesso não autorizado ao HCP Terraform, que ficou suspenso por cerca de cinco dias e meio. Um "pequeno subconjunto" de clientes foi afetado e notificado diretamente.
> - A HashiCorp **não divulgou** como o invasor entrou, quais dados foram lidos nem se os dois eventos estão ligados. Trate qualquer afirmação além do boletim oficial como hipótese.
> - A lição vale para qualquer plataforma de IaC, gerenciada ou própria: o lugar onde o `plan` e o `apply` rodam guarda state, variáveis, tokens e relações de confiança com a sua nuvem. É um sistema **tier zero**.
> - Defesas que dão resultado já: inventário e rotação de credenciais, OIDC com escopo exato e papéis separados para plan e apply, segredos fora do state, lock file com hashes, módulos fixados, policy as code no pipeline e logs de auditoria exportados.

---

> **Como ler este artigo.** Todo link aponta para comunicado oficial, documentação ou pesquisa publicada. Separei o que a HashiCorp confirmou do que foi reportado por terceiros. Quando uma ideia é minha, e não da fonte, eu marco como **leitura minha**. O código é simplificado para explicar o desenho: adapte nomes, versões e permissões ao seu ambiente e teste em dev antes. Fatos conferidos em 17/12/2026. A HashiCorp concluiu a apuração sobre as chaves de assinatura, mas ainda não divulgou a causa nem o escopo do acesso ao HCP Terraform.

---

## O que aconteceu

A fonte primária é o boletim [HCSEC-2026-64](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844), atualizado várias vezes, junto com a [página de status do incidente](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W). Os horários abaixo estão em UTC, como no boletim.

| Data | O que a HashiCorp confirmou |
|---|---|
| 05/12 | Identificou atividade potencialmente maliciosa nos sistemas de CI e iniciou contenção. |
| 07/12, 18:51 | Publicou o boletim, restringiu novas releases, começou a rotacionar credenciais e divulgou indicadores de comprometimento (três IPs e dois domínios). |
| 08/12, 21:49 | Não encontrou evidência de comprometimento ou exfiltração da chave de assinatura Signore1, nem assinatura não autorizada entre 4 e 8/12. |
| 09/12, 16:13 | Identificou acesso não autorizado no ambiente do HCP Terraform e suspendeu o serviço. Produtos self-managed (Terraform, Vault, Packer, Boundary, Consul, Nomad) não foram afetados. |
| 11/12, 18:25 | Informou que "um pequeno subconjunto de clientes" foi impactado e notificado diretamente. |
| 15/12, 05:33 | Serviço restaurado (noite de 14/12 no horário dos EUA). Auto-apply desligado em todos os workspaces. Retenção de audit log estendida até 26/11 para planos Standard e Premium, valendo até 28/12; depois volta aos 14 dias normais. Concluiu a apuração sobre as chaves de assinatura: nenhuma assinatura não autorizada entre 4 e 12/12. Cada organização religa as operações e o auto-apply por conta própria. |

Na restauração, a HashiCorp listou o endurecimento que fez: rotação de credenciais de nuvem, de serviço para serviço, de controle de versão e de chaves criptográficas internas; nova segmentação de rede e políticas de confiança; reconstrução da infraestrutura de hospedagem e deploy do HCP Terraform; e remoção de **todos os bots** da organização no GitHub. Ela também afirma ter verificado a autenticidade das releases e de 16 canais oficiais de distribuição, incluindo o Terraform Registry. Providers de terceiros, comunitários e de parceiros ficaram **fora** desse escopo.

### O que foi reportado por terceiros

A [Aikido Security](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access) e o [BleepingComputer](https://bleepingcomputer.com/news/security/hashicorp-confirms-terraform-cloud-breach-suspends-services) relatam que duas contas de automação do GitHub da HashiCorp enviaram workflows e testes que roubavam segredos para 12 repositórios, e que credenciais saíram do CI de pelo menos seis deles, incluindo os providers de AWS, Azure e Google. Segundo esses relatos, nada chegou a uma branch padrão ou a uma release. A HashiCorp não confirmou esses detalhes.

### O que os clientes relataram

Segundo o [TechTarget](https://www.techtarget.com/news/hashicorps-sparse-crisis-comms-erode-customer-trust/877236/), a Ataccama revogou o acesso do HCP Terraform às contas de AWS e Azure poucas horas após a suspensão e terminou de rotacionar os segredos em 13/12. Como não conseguiu recuperar os arquivos de state junto à HashiCorp, reconstruiu o state internamente. A mesma reportagem cita a LanceDB antecipando a migração para uma ferramenta própria. No ecossistema Microsoft, o time do [Azure Verified Modules](https://azure.github.io/Azure-Verified-Modules/news/hcp-terraform-incident-hcsec-2026-64/) continuou lançando módulos no GitHub, mas não conseguiu publicá-los no Terraform Registry durante a indisponibilidade; as versões atrasadas saíram depois da restauração.

### O que ainda não se sabe

- Como e quando começou o acesso ao HCP Terraform.
- Se state, variáveis, tokens ou credenciais de clientes foram lidos.
- Se o ataque ao CI e o acesso ao HCP Terraform estão ligados.
- Quais foram os critérios para considerar um cliente impactado.

A [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-hcp-terraform-breach-state-credentials-202/) faz a mesma ressalva: a lista de ativos expostos que circula por aí é a lista do que o HCP Terraform **guarda**, não do que foi confirmado como acessado.

## Por que isso importa para quem usa Terraform

Um pipeline de IaC precisa de permissão para criar, alterar e destruir infraestrutura. Quem controla o lugar onde ele roda controla, na prática, a sua nuvem. A CSA recomenda classificar control planes de IaC como **sistemas tier zero**, no mesmo nível de um provedor de identidade ou de um controlador de domínio.

Isso vale para o HCP Terraform e para qualquer alternativa: Terraform Enterprise, Spacelift, env0, Scalr, Atlantis ou o seu próprio GitHub Actions com um storage de state. O incidente só deixou visível o que já estava lá.

O episódio também não é inédito. Em janeiro de 2023, a CircleCI pediu que [todos os clientes rotacionassem todos os segredos](https://circleci.com/blog/jan-4-2023-incident-report) depois de um comprometimento na própria plataforma. E o relatório [State of Secrets Sprawl 2026](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/), da GitGuardian, mostra por que esse tipo de incidente dói tanto: mais de 64% dos segredos confirmados como válidos em 2022 ainda funcionavam em janeiro de 2026, e 59% das máquinas comprometidas no conjunto de dados do Shai-Hulud 2 eram runners de CI/CD, não estações de desenvolvedores.

## Os cinco riscos estruturais de IaC

### 1. State com segredos em texto puro

A [documentação do Terraform](https://developer.hashicorp.com/terraform/language/state/sensitive-data) é direta: o state é um arquivo em texto puro que inclui os valores secretos definidos na configuração, e os arquivos de plan também. Marcar uma variável como `sensitive` esconde o valor da saída do terminal, mas não do state. Criptografia em repouso protege o disco; não protege contra quem tem permissão de leitura no backend.

### 2. Credenciais de longa duração

Client secrets de service principal, access keys de IAM e chaves de conta de serviço guardadas como variáveis de workspace continuam válidas até alguém rotacionar. Se vazarem, quem tem a chave entra sem passar pela plataforma de IaC e sem deixar rastro nela.

### 3. OIDC remove o segredo, mas desloca a confiança

Credenciais dinâmicas são o caminho certo, e eu as recomendo abaixo. Ainda assim, vale entender o que elas mudam. No HCP Terraform, o token de identidade é [assinado pela própria plataforma](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens), com issuer `https://app.terraform.io`, e a sua nuvem aceita esse token conforme a regra de confiança que você configurou.

**Leitura minha:** com OIDC, não existe segredo estático para roubar, mas a plataforma que emite o token vira a âncora de confiança. Uma regra de confiança ampla, como `organization:minha-org:project:*:workspace:*:run_phase:*`, deixa qualquer workspace da organização assumir o papel. Uma regra exata, por workspace e por fase, limita o estrago a um papel específico. A HashiCorp não informou se as chaves de assinatura de tokens de workload foram afetadas; não há base para afirmar que foram.

O mesmo vale para tokens de agentes self-hosted, tokens de usuário, de equipe e de organização, conexões OAuth com o GitHub e GitHub Apps instaladas: tudo isso é credencial que dá acesso a algo.

### 4. Supply chain de providers e módulos

O [lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock) (`.terraform.lock.hcl`) registra a versão exata e os hashes de cada **provider**. Ele não cobre módulos: o Terraform escolhe a versão mais nova de um módulo remoto que satisfaz a restrição. Um `version = "~> 3.0"` em um módulo do Registry, ou um `?ref=main` em um módulo Git, puxa código novo sem revisão a cada `init`.

### 5. Auto-apply, drift e logs curtos

A HashiCorp desligou o auto-apply de todos os workspaces na restauração. É um sinal claro de onde está o risco: um apply sem aprovação humana executa o que estiver no plan, venha de onde vier. E com 14 dias de retenção padrão de audit log, um acesso que começou três semanas antes da detecção não deixa rastro na plataforma, a menos que você exporte os logs.

## O que fazer agora, se você usa HCP Terraform

1. **Verifique se você recebeu notificação** da HashiCorp ou da IBM. Se recebeu, trate como comprometidas todas as credenciais guardadas ou alcançáveis pela organização e rotacione já, como recomenda a CSA.
2. **Exporte o audit trail antes de 28/12** pela [Audit trails API](https://developer.hashicorp.com/terraform/cloud-docs/api-docs/audit-trails), enquanto a retenção estendida até 26/11 está disponível.
3. **Faça o inventário**: variáveis e variable sets com credenciais, segredos dentro do state, tokens de usuário, equipe, organização e agentes, conexões VCS e regras de confiança OIDC.
4. **Rotacione na ordem que reduz exposição**: credenciais de nuvem primeiro, depois tokens da plataforma, conexões VCS e GitHub Apps, e por fim segredos embutidos no state (senhas de banco, chaves geradas).
5. **Cruze os logs da nuvem** (Azure Activity Log, Entra sign-in logs, CloudTrail, Cloud Audit Logs) a partir de 05/12 com os IOCs do boletim e com as execuções que você reconhece.
6. **Reative o auto-apply só onde fizer sentido.** Em produção, a minha recomendação é não reativar.
7. **Pause upgrades automáticos** de Terraform e providers, como a HashiCorp orientou em 07/12. Até 17/12 ela não tinha retirado essa orientação nem respondido publicamente a [quem perguntou no fórum](https://discuss.hashicorp.com/t/hcsec-2026-64-clarification-on-provider-release-security-and-resuming-automated-upgrades/78944) se já dá para retomar.

## Defesas que valem para qualquer plataforma

### Credenciais dinâmicas com escopo exato

No Azure, a regra de federação do Entra ID compara o subject por **igualdade exata**. Isso joga a seu favor. No HCP Terraform, use um app registration para plan, com leitura, e outro para apply, com escrita, cada um com a sua credencial federada ([documentação](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/azure-configuration)):

```hcl
# Variáveis do workspace no HCP Terraform
# TFC_AZURE_PROVIDER_AUTH   = true
# TFC_AZURE_PLAN_CLIENT_ID  = <app de leitura>
# TFC_AZURE_APPLY_CLIENT_ID = <app de escrita>

resource "azuread_application_federated_identity_credential" "plan" {
  application_id = azuread_application.tf_plan.id
  display_name   = "hcp-aks-core-prod-plan"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://app.terraform.io"
  subject        = "organization:minha-org:project:plataforma:workspace:aks-core-prod-brs-01:run_phase:plan"
}

resource "azuread_application_federated_identity_credential" "apply" {
  application_id = azuread_application.tf_apply.id
  display_name   = "hcp-aks-core-prod-apply"
  audiences      = ["api://AzureADTokenExchange"]
  issuer         = "https://app.terraform.io"
  subject        = "organization:minha-org:project:plataforma:workspace:aks-core-prod-brs-01:run_phase:apply"
}
```

No GitHub Actions, o desenho é o mesmo com o [OIDC do GitHub](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-azure): amarre o subject a um environment protegido (`repo:minha-org/infra:environment:prod`) e exija aprovação nesse environment. Na AWS, use `StringEquals` no claim `sub`, não `StringLike` com curinga.

### Segredos fora do state

Desde o Terraform 1.10 existem [valores efêmeros](https://www.hashicorp.com/blog/ephemeral-values-in-terraform), e o 1.11 trouxe os [argumentos write-only](https://developer.hashicorp.com/terraform/language/manage-sensitive-data/write-only), que nunca são gravados no plan nem no state. Vários recursos do `azurerm`, `aws` e `google` já aceitam ([lista no anúncio](https://hashicorp.com/blog/terraform-1-11-ephemeral-values-managed-resources-write-only-arguments)):

```hcl
ephemeral "random_password" "pg_admin" {
  length  = 32
  special = true
}

resource "azurerm_postgresql_flexible_server" "orders" {
  # ... demais argumentos
  administrator_login               = "pgadmin"
  administrator_password_wo         = ephemeral.random_password.pg_admin.result
  administrator_password_wo_version = 1 # incremente para trocar a senha
}
```

Como o valor não fica em lugar nenhum, você precisa guardá-lo em um cofre no mesmo fluxo ou, melhor ainda, eliminar a senha: no PostgreSQL Flexible Server e no Azure SQL, autenticação pelo Entra ID com identidade gerenciada remove esse segredo da equação. Confira a versão mínima do provider na documentação de cada recurso.

### State remoto, criptografado e com acesso mínimo

Para quem mantém o state no Azure Storage, o [backend azurerm](https://developer.hashicorp.com/terraform/language/backend/azurerm) aceita OIDC e autenticação Entra ID no lugar de chaves da conta:

```hcl
terraform {
  backend "azurerm" {
    resource_group_name  = "rg-tfstate-prod-brs-01"
    storage_account_name = "sttfstateprodbrs01"
    container_name       = "tfstate"
    key                  = "aks-core-prod-brs-01.tfstate"
    use_oidc             = true
    use_azuread_auth     = true
  }
}
```

Na conta de storage, desabilite shared keys (`shared_access_key_enabled = false`), use private endpoint, versionamento de blobs e soft delete, e conceda `Storage Blob Data Contributor` no escopo do container, só para a identidade de apply. Um state por stack, como mostrei na [Parte 1 da série sobre stacks](/blog/pt-br/2026-11-21/parametros-no-pipeline-escolha-o-que-provisionar/), também limita o que uma identidade enxerga.

Quem usa OpenTofu tem uma camada a mais: [criptografia de state e plan no cliente](https://opentofu.org/docs/language/state/encryption), com chaves no Azure Key Vault, AWS KMS, GCP KMS ou OpenBao. O backend guarda só texto cifrado.

```hcl
terraform {
  encryption {
    key_provider "azure_vault" "kv" {
      vault_uri      = "https://kv-tfstate-prod-brs-01.vault.azure.net"
      vault_key_name = "tfstate-aks-core-prod-brs-01" # uma chave por state
      key_length     = 32
    }
    method "aes_gcm" "main" {
      keys = key_provider.azure_vault.kv
    }
    state {
      method   = method.aes_gcm.main
      enforced = true
    }
    plan {
      method   = method.aes_gcm.main
      enforced = true
    }
  }
}
```

Em um projeto existente, a migração exige um método `unencrypted` em um bloco `fallback` durante a primeira execução. Faça backup do state e das chaves antes: sem a chave, o state fica ilegível.

### Supply chain fixada

```bash
# Registra hashes de todas as plataformas que rodam o código
terraform providers lock \
  -platform=linux_amd64 \
  -platform=darwin_arm64 \
  -platform=windows_amd64

# No CI, falhe se o lock file precisar mudar
terraform init -lockfile=readonly
```

Faça commit do `.terraform.lock.hcl`. Para módulos, use versão exata (`version = "3.2.1"`) no Registry e um SHA de commit em módulos Git (`?ref=<sha>`). Uma atualização de dependência vira um pull request revisado, não um efeito colateral do `init`.

### Policy as code e scanning no pipeline

Use duas camadas: análise estática do código e avaliação do plan, que mostra o que de fato vai mudar.

```bash
terraform plan -out tfplan
terraform show -json tfplan > tfplan.json

checkov -f tfplan.json            # regras prontas de segurança
trivy config .                    # sucessor do tfsec
conftest test tfplan.json -p policy/
```

```rego
# policy/storage.rego
package main

import rego.v1

deny contains msg if {
  some rc in input.resource_changes
  rc.type == "azurerm_storage_account"
  rc.change.after.shared_access_key_enabled == true
  msg := sprintf("%s: desabilite shared keys e use Entra ID", [rc.address])
}
```

[Checkov](https://github.com/bridgecrewio/checkov) e [Trivy](https://github.com/aquasecurity/tfsec/blob/master/tfsec-to-trivy-migration-guide.md) trazem centenas de regras prontas. [OPA com Conftest](https://openpolicyagent.org/ecosystem/terraform) e [Sentinel](https://developer.hashicorp.com/sentinel) servem para regras da sua organização. Some a isso um scanner de segredos (Gitleaks, GitGuardian ou o secret scanning do GitHub) no repositório de infraestrutura.

### Apply com aprovação e logs fora da plataforma

- Apply em produção só depois de aprovação humana sobre o plan salvo, nunca sobre um plan novo.
- Exporte audit logs da plataforma de IaC e os logs da nuvem para o seu SIEM (Microsoft Sentinel, Splunk, o que você já usa). O HCP Terraform tem [integração com Splunk](https://developer.hashicorp.com/terraform/cloud-docs/integrations/splunk) e a API de audit trails.
- Rode detecção de drift agendada. Um recurso alterado fora do pipeline é sinal operacional e, às vezes, de segurança.

### Plano de contingência

O HCP Terraform ficou fora do ar por cerca de cinco dias e meio, de 09/12 a 15/12. O caso da Ataccama, que precisou reconstruir o state por conta própria, mostra o custo de não ter uma cópia. **Leitura minha:** toda equipe que depende de uma plataforma de IaC gerenciada precisa de um procedimento documentado para rodar o Terraform fora dela. Isso significa ter uma cópia exportada e atualizada do state, identidades de break-glass com uso auditado e um runbook testado pelo menos uma vez por semestre.

## Alternativas, prós e contras

| Opção | Prós | Contras | Impacto |
|---|---|---|---|
| Continuar no HCP Terraform, endurecido | Sem migração. Sentinel, credenciais dinâmicas por fase, run tasks e políticas já integrados. A HashiCorp reconstruiu a infraestrutura. | Concentra state, execução e confiança em um terceiro. Causa e escopo do acesso ainda não divulgados. Retenção padrão de audit log curta. | Baixo esforço. Exige revisão de confiança OIDC, export de logs e plano de contingência. |
| Outra plataforma gerenciada (Spacelift, env0, Scalr) | Recursos parecidos, alguns com suporte nativo a OpenTofu. | Mesmo risco estrutural de tier zero, só que com outro fornecedor. Custo de migração. | Médio. A decisão deve vir de due diligence de segurança, não da notícia. |
| Pipeline próprio (GitHub Actions ou Azure DevOps) com state no seu storage | State, chaves e logs na sua conta. Controle total de rede e de identidade. | Você vira o operador: locking, aprovações, drift, políticas e runners são responsabilidade sua. O CI também é tier zero. | Médio a alto. Faz sentido para quem já tem maturidade de plataforma. |
| OpenTofu com criptografia de state no cliente | O backend nunca vê o state em claro. Projeto open source na [CNCF](https://www.cncf.io/projects/opentofu/). Compatível com a maior parte do código Terraform. | Divergência crescente de recursos entre os dois projetos. Gestão de chaves passa a ser crítica. | Médio. Pode ser combinado com qualquer uma das opções acima. |

**Leitura minha:** trocar de ferramenta não resolve o problema se as credenciais continuarem estáticas e o state continuar cheio de segredos. A maior redução de risco vem dos controles da seção anterior, e eles funcionam em qualquer uma das quatro opções.

## Fechando

O incidente no HCP Terraform não mostrou uma falha do Terraform como linguagem. Ele mostrou quanto poder fica concentrado no lugar onde o IaC roda. Se eu tivesse que escolher três ações para esta semana, seriam: exportar os audit logs antes de 28/12, trocar qualquer credencial estática de workspace por OIDC com subject exato e separado por fase, e tirar senhas do state com argumentos write-only ou identidade gerenciada.

## Perguntas frequentes

**Quem usa Terraform self-managed ou Terraform Enterprise precisa fazer alguma coisa?**
Segundo a HashiCorp, esses produtos não foram afetados pelo acesso ao HCP Terraform. As recomendações da própria HashiCorp para todos os usuários continuam valendo: lock file com hashes, providers de fontes oficiais e upgrades automáticos pausados até a HashiCorp retirar a orientação de 07/12.

**Se eu já uso credenciais dinâmicas, preciso rotacionar algo?**
Não há segredo estático de nuvem para rotacionar, mas revise as regras de confiança. Subjects com curinga e um único papel para plan e apply ampliam o que um token emitido pela plataforma consegue fazer.

**Migrar para OpenTofu resolve o problema?**
Não sozinho. A criptografia de state no cliente reduz o que um backend comprometido expõe, mas credenciais estáticas, módulos sem versão fixa e apply sem aprovação continuam sendo risco em qualquer ferramenta.

## Referências

- HashiCorp, [HCSEC-2026-64: Security Update Regarding HashiCorp CI Systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-15-2026/78844)
- HashiCorp Status, [incidente do HCP Terraform](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W)
- Cloud Security Alliance, [HCP Terraform Breach: When the IaC Control Plane Holds Your Cloud Keys](https://labs.cloudsecurityalliance.org/research/csa-research-note-hcp-terraform-breach-state-credentials-202/)
- HashiCorp Discuss, [HCSEC-2026-64: Clarification on provider release security and resuming automated upgrades](https://discuss.hashicorp.com/t/hcsec-2026-64-clarification-on-provider-release-security-and-resuming-automated-upgrades/78944)
- TechTarget, [HashiCorp's sparse crisis comms erode customer trust](https://www.techtarget.com/news/hashicorps-sparse-crisis-comms-erode-customer-trust/877236/)
- Azure Verified Modules, [AVM Impact from the HCP Terraform Incident (HCSEC-2026-64)](https://azure.github.io/Azure-Verified-Modules/news/hcp-terraform-incident-hcsec-2026-64/)
- Aikido Security, [HashiCorp suspends HCP Terraform after finding unauthorized access](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access)
- The Hacker News, [HashiCorp Confirms HCP Terraform Breach Impacted Customers](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)
- GitGuardian, [The State of Secrets Sprawl 2026](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/)
- CircleCI, [Incident report for January 4, 2023](https://circleci.com/blog/jan-4-2023-incident-report)
- Terraform, [Sensitive data in state](https://developer.hashicorp.com/terraform/language/state/sensitive-data), [Dependency lock file](https://developer.hashicorp.com/terraform/language/files/dependency-lock), [Workload identity tokens](https://developer.hashicorp.com/terraform/cloud-docs/dynamic-provider-credentials/workload-identity-tokens)
- OpenTofu, [State and plan encryption](https://opentofu.org/docs/language/state/encryption)
