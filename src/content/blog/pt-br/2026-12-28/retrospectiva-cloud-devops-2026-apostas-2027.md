---
title: "2026 em cloud e DevOps: o que mudou de verdade e 5 apostas para 2027"
description: "Um balanço de quem passou o ano em projeto: agentes saindo do piloto, IaC virando sistema crítico, custo de IA entrando no FinOps. E as cinco apostas que guiam a pauta do blog em janeiro e fevereiro."
pubDate: 2026-12-28
heroImage: ../../../../assets/blog/retrospectiva-cloud-devops-2026.webp
author:
  name: "Felipe Rezende"
  role: "Cloud & DevOps Architect"
  url: "https://www.linkedin.com/in/rezendesfelipe/"
category: "Cloud & DevOps"
tags: ["retrospectiva", "tendencias", "agentes-de-ia", "finops", "iac", "devops", "platform-engineering"]
readingTime: "7 min"
translationKey: retrospective-2026-bets-2027
lang: "pt"
draft: false
---

> **TL;DR**
> - Agentes saíram do piloto. Segundo o Octoverse do GitHub, em março 17% dos pull requests começavam com um agente; em setembro, mais de 40%.
> - IaC virou sistema crítico. O incidente no HCP Terraform e o apagão do Azure Storage mostraram que pipeline e plataforma também são superfície de ataque e ponto único de falha.
> - Custo de IA entrou no FinOps. No State of FinOps 2026, 98% dos times dizem gerenciar gasto com IA.
> - Minhas 5 apostas para 2027: identidade por agente, harness para agentes de código, FinOps para IA no caminho da requisição, IaC com cadeia de suprimentos verificada e resiliência pensada para falha de software, não só física.

---

> **Como ler este texto.** É um texto curto, para a semana de festas. Os números vêm das fontes primárias linkadas em cada trecho. Quando a ideia é minha, e não da fonte, eu marco como **leitura minha**. Fatos conferidos em 28/12/2026.

---

## O que mudou de verdade em 2026

### 1. Agentes saíram do piloto

O dado que melhor resume o ano está no [Octoverse 2026 do GitHub](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/), que cobre outubro de 2025 a setembro de 2026:

| Indicador | Valor |
|---|---|
| PRs iniciados por agente | 17% em março, mais de 40% em setembro |
| PRs iniciados por agente em setembro | 110 milhões, cerca de 6 vezes março |
| Pushes em 12 meses | 17,9 bilhões |
| Commits (público e privado) | 34,3 bilhões |
| Jobs do GitHub Actions | cerca de 124 milhões por dia |
| Uso de recursos agênticos no Copilot | 55% dos usuários ativos, contra 35% um ano antes |

A [pesquisa de desenvolvedores 2026 do Stack Overflow](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/), com mais de 30 mil respostas, confirma o movimento do outro lado: 66% de quem usa IA já usa agentes de código, e 73% desses usam todo dia.

O detalhe que importa para quem cuida de operação: só **20%** usam IA para deploy, operação ou troubleshooting de produção. O agente escreve muito código, mas ainda entra pouco no caminho de produção.

**Leitura minha.** Nos meus projetos, a conversa mudou de "vamos testar um agente?" para "quem aprova o que o agente abriu?". O gargalo deixou de ser gerar código e passou a ser revisar, testar e governar.

### 2. IaC virou sistema crítico

Dois eventos de dezembro deixaram isso claro, e escrevi sobre os dois aqui no blog:

- O [incidente no HCP Terraform](/blog/pt-br/2026-12-17/seguranca-de-iac-depois-do-incidente-hcp-terraform/) mostrou que a plataforma que executa o seu `plan` e o seu `apply` guarda credenciais com poder de mudar toda a nuvem. Pipeline de IaC é ativo de segurança, não só ferramenta.
- O [apagão do Azure Storage de 13/12](/blog/pt-br/2026-12-23/apagao-azure-storage-licoes-de-resiliencia/) mostrou que zona e região pareada protegem contra falha física, não contra um defeito de software que roda em todas as cópias.

O GitHub dá a escala do lado da automação: o push protection rodou 5,8 bilhões de varreduras no ano, e mais de 30 milhões de PRs do Dependabot foram mergeados, cerca do dobro de 2025 ([Octoverse](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)).

### 3. Custo de IA entrou no FinOps

O [State of FinOps 2026](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1), da FinOps Foundation, traz o número que fecha a discussão: **98%** dos times de FinOps dizem gerenciar gasto com IA. A pesquisa ouviu 1.192 profissionais, e FinOps para IA aparece como a principal prioridade para os próximos anos, segundo a [análise da Finout](https://www.finout.io/blog/state-of-finops-2026-report-key-trends-insights-and-what-comes-next) sobre o relatório.

**Leitura minha.** Custo de token é variável, cresce com o uso e não aparece no orçamento de infraestrutura tradicional. Quem só olha a fatura no fim do mês descobre o problema tarde demais.

---

## 5 apostas para 2027

As apostas abaixo cruzam o que vi em projeto com as [tendências estratégicas para 2027 do Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027), publicadas em 20/10/2026. Elas guiam a pauta do blog em janeiro e fevereiro.

### Aposta 1: cada agente com a sua identidade

O Gartner listou **AI Agent Identity** entre as dez tendências e prevê que, até 2028, 25% das violações de segurança em empresas virão de abuso de agentes de IA, por privilégios de máquina sem gestão e práticas antigas de credencial.

| Prós | Contras |
|---|---|
| Rastreabilidade: cada ação tem um dono | Mais identidades para gerir e revisar |
| Permissão mínima por tarefa | Ferramentas de IAM ainda pensadas para humano e serviço |
| Revogação rápida quando algo sai do esperado | Custo inicial de desenho e governança |

**Impacto:** agente compartilhando token de pipeline ou chave de serviço vai virar achado de auditoria.

### Aposta 2: harness para agentes de código

**Agent Coding Harness** também está na lista do Gartner. Na prática, é o conjunto de testes, sandbox, políticas e revisão que cerca o agente. O Octoverse mostra que repositórios novos com arquivo de configuração de agente tiveram oito vezes mais commits do que os sem.

**Impacto:** o time de plataforma passa a entregar o ambiente onde o agente trabalha, não só o ambiente onde o código roda.

### Aposta 3: FinOps para IA no caminho da requisição

Com 98% dos times já cuidando de gasto com IA, a próxima etapa é controlar custo antes da chamada: orçamento por agente, por time e por caso de uso, aplicado no gateway, e não só relatório depois.

| Prós | Contras |
|---|---|
| Evita surpresa na fatura | Mais um componente no caminho crítico |
| Liga custo a valor de negócio | Exige etiquetagem e dono para cada consumo |

### Aposta 4: IaC com cadeia de suprimentos verificada

**Leitura minha**, puxada pelo incidente do HCP Terraform: em 2027, módulos e providers assinados, credenciais de curta duração via OIDC e separação entre quem planeja e quem aplica vão sair do "bom ter" e entrar no checklist mínimo. O **Autonomous Exposure Remediation** do Gartner aponta na mesma direção: correção automática só funciona se o pipeline for confiável.

### Aposta 5: resiliência contra falha de software

**Leitura minha**, puxada pelo apagão do Azure Storage: desenho de DR vai precisar responder "e se o defeito estiver em todas as regiões?". Isso inclui failover ensaiado, dependências escondidas mapeadas (identidade, DNS, Key Vault, registry) e, em alguns casos, cópia fora do provedor. A tendência de **Sovereign Tech** do Gartner, que prevê mais de 75% das organizações fora dos EUA com estratégia de soberania digital até 2030, reforça esse movimento.

---

## O que eu não sei ainda

- Se a curva de PRs iniciados por agente continua subindo no mesmo ritmo ou se estabiliza quando a revisão vira gargalo.
- Quanto do gasto com IA as empresas conseguem atribuir a valor de negócio. As pesquisas mostram que os times gerenciam o custo, não que conseguem medir o retorno.
- A revisão final da Microsoft sobre o apagão de 13/12, que ainda não tinha saído quando conferi.

---

## Referências

- GitHub. [Octoverse: Commits, pushes reach new highs in 2026 as developers build with agents](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/). 28/10/2026.
- Stack Overflow. [The results of the 2026 Developer Survey are here](https://stackoverflow.blog/2026/10/06/the-results-of-the-2026-developer-survey-are-here/). 06/10/2026.
- Gartner. [Gartner Identifies the Top Strategic Technology Trends for 2027](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027). 20/10/2026.
- FinOps Foundation e Linux Foundation. [State of FinOps survey: AI value and skills top priorities](https://www.linuxfoundation.org/press/state-of-finops-survey-ai-value-and-skills-top-priorities-as-finops-matures-across-technology-value-98-manage-ai-90-saas-64-licensing-48-data-center-1).
- Finout. [State of FinOps 2026 report: key trends and insights](https://www.finout.io/blog/state-of-finops-2026-report-key-trends-insights-and-what-comes-next).

Qual dessas apostas já aparece nos seus projetos? E qual você acha que eu errei?
