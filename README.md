# AWS Architect Utils

🇧🇷 Português | [🇺🇸 English](README.en.md)

Um especialista em arquitetura AWS empacotado como **Power** para o [Kiro](https://kiro.dev). Adiciona às suas sessões estimativas de preço, revisões Well-Architected, Architecture Decision Records (ADRs), diagramas draw.io, avaliações de segurança, otimização de custos e planejamento de migração. Você só conversa sobre AWS em linguagem natural e a capacidade certa é ativada.

> 📖 English documentation: [README.en.md](README.en.md)

## Índice

- [O que é um Power?](#o-que-é-um-power)
- [O que está incluído](#o-que-está-incluído)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Verificando a instalação](#verificando-a-instalação)
- [Seu primeiro prompt](#seu-primeiro-prompt)
- [Como a ativação funciona](#como-a-ativação-funciona)
- [Skills em detalhe](#skills-em-detalhe)
- [Combinando skills: fluxos de exemplo](#combinando-skills-fluxos-de-exemplo)
- [Bom saber (limitações)](#bom-saber-limitações)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Solução de problemas](#solução-de-problemas)
- [Créditos](#créditos)
- [Licença e autor](#licença-e-autor)

## O que é um Power?

Um Power é um pacote instalável que ensina o Kiro a executar um trabalho específico. Ele reúne até três coisas:

| Peça | O que é | Neste Power |
|---|---|---|
| **Skills** | Instruções em Markdown (`SKILL.md`) que descrevem *como* executar uma tarefa passo a passo | 12 skills de arquitetura AWS |
| **Servidores MCP** | Ferramentas externas que o Kiro pode chamar (APIs, calculadoras, fontes de dados) | 2 servidores de preços AWS |
| **Manifesto** | Metadados usados para descoberta (`plugin.json`) | Nome, versão, palavras-chave, licença |

Na prática: em vez de escrever um prompt longo como "aja como um Solutions Architect AWS, siga o Well-Architected Framework, avalie os 6 pilares, priorize os achados...", você instala este Power e diz apenas **"faça uma revisão Well-Architected da minha arquitetura"**. O Kiro carrega a skill correspondente e segue um processo estruturado e consistente.

## O que está incluído

**Servidores MCP (ferramentas que o Kiro pode chamar)**

| Servidor | O que fornece |
|---|---|
| `aws-pricing-calculator` | Monta estimativas no AWS Pricing Calculator e exporta um link compartilhável `calculator.aws` |
| `aws-pricing-api` | Preços unitários oficiais da AWS Price List API, usados pela `cost-optimization-audit` para citar preços com fonte e data |

**Skills (as tarefas que o Kiro sabe executar)**

| Skill | O que faz |
|---|---|
| `wa-review` | Revisão Well-Architected completa nos 6 pilares, com achados priorizados |
| `cost-optimization-audit` | Identifica desperdício, oportunidades de right-sizing e melhorias no modelo de preço (Reserved Instances, Savings Plans, Spot) |
| `pricing-estimate` | Monta uma estimativa de custo com vários serviços e gera um link compartilhável `calculator.aws` |
| `architecture-decision-record` | Gera ADRs alinhados ao Well-Architected: contexto, opções avaliadas e trade-offs |
| `security-assessment` | Avalia a postura de segurança com base no pilar Security do WA (identidade, detecção, proteção de dados, resposta a incidentes) |
| `reliability-improvement-plan` | Encontra pontos únicos de falha (SPOFs), avalia RTO/RPO e DR e produz um plano de correção em fases |
| `performance-efficiency` | Avalia escolha de compute, cache, escalabilidade e eficiência de dados |
| `migration-readiness` | Avalia a prontidão para migração usando os 7 Rs (rehost, replatform, refactor, ...) |
| `sustainability-optimization` | Reduz a pegada de carbono com eficiência de recursos, Graviton e serviços gerenciados |
| `aws-architecture-diagram` | Gera diagramas `.drawio` com ícones oficiais da AWS e um guia complementar em markdown |
| `well-architected-principles` | Princípios centrais do Well-Architected aplicados a qualquer revisão ou desenho de arquitetura |
| `wa-guardrails` | Gera controles preventivos e detectivos (regras do AWS Config, SCPs, alarmes, checks de IaC) para manter a carga de trabalho alinhada ao Well-Architected |

## Pré-requisitos

| Requisito | Usado por | Observações |
|---|---|---|
| [Kiro IDE](https://kiro.dev) | Tudo | Powers são um recurso do Kiro |
| **Node.js + npx** | `aws-pricing-calculator` | Baixe em [nodejs.org](https://nodejs.org) |
| **Python + uv/uvx** | `aws-pricing-api` (`cost-optimization-audit`) | Instalação: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **Credenciais AWS** | `aws-pricing-api` (`cost-optimization-audit`) | `~/.aws/credentials` ou variáveis de ambiente. Permissões mínimas: `pricing:*` (cobre `GetProducts`, `DescribeServices`, `ListPriceLists`, `GetPriceListFileUrl`) |
| **Playwright + Chromium** (opcional) | `pricing-estimate` | Necessário só para ler o custo calculado pela AWS (`get_estimate_cost`). O Kiro mostra os comandos de instalação e pede confirmação antes |
| [draw.io](https://www.drawio.com) (opcional) | `aws-architecture-diagram` | Necessário apenas para abrir, editar e exportar os arquivos `.drawio` gerados. O app desktop ou a versão web funcionam |

> As skills que não usam preços (revisões, ADRs, segurança etc.) trabalham com as informações que você passa ao Kiro. Elas não fazem varredura na sua conta AWS.

## Instalação

### Kiro IDE (recomendado)

1. Abra o Kiro IDE
2. Abra o painel **Powers**
3. Clique em **Add Custom Power**
4. Selecione **Import power from GitHub**
5. Informe: `https://github.com/gaioso-blog/aws-architect-utils`
6. Clique em **Install**

### Manual (diretório local)

```bash
git clone https://github.com/gaioso-blog/aws-architect-utils ~/Documents/powers/aws-architect-utils
```

Depois, no Kiro IDE: painel Powers → **Add Custom Power** → **Local Directory** → selecione a pasta clonada.

## Verificando a instalação

1. No painel Powers, confirme que **aws-architect-utils** aparece como instalado.
2. Confira os servidores MCP `aws-pricing-calculator` e `aws-pricing-api` na visão de MCP Servers do Kiro. Eles devem aparecer como conectados (na primeira execução pode demorar um pouco, pois `npx`/`uvx` baixam os pacotes).
3. Confirme que suas credenciais AWS funcionam:

```bash
aws sts get-caller-identity
```

4. Teste um prompt rápido (próxima seção).

Se algo falhar, veja [Solução de problemas](#solução-de-problemas).

## Seu primeiro prompt

Abra um chat no Kiro e digite, por exemplo:

```
Quanto custaria uma API serverless com 10M de requisições/mês na AWS? Me dê um link do calculator.
```

O que esperar:

1. O Kiro reconhece a intenção e carrega a skill `pricing-estimate`.
2. Ele pergunta o que precisa saber (por exemplo, **região** e perfil de uso). Ele nunca assume uma região.
3. Consulta as ferramentas de preço, monta a estimativa e devolve um link compartilhável do `calculator.aws`.

## Como a ativação funciona

Você não precisa chamar skills pelo nome nem usar comandos especiais. Cada skill tem uma descrição com um gatilho "Use when...", e o Kiro compara com a sua mensagem:

| Você diz... | Skill ativada |
|---|---|
| "estime o custo de uma API serverless" | `pricing-estimate` |
| "faça uma revisão Well-Architected" | `wa-review` |
| "crie um diagrama draw.io" | `aws-architecture-diagram` |
| "avalie a postura de segurança da minha AWS" | `security-assessment` |

As palavras-chave do `plugin.json` (`aws`, `well-architected`, `pricing-estimate`, `aws-architecture-diagram`, `cost-optimization`, `cloud-migration`, `security-assessment`) servem para **descoberta e busca** no diretório de Powers, não para ativação no chat.

**Dica:** quanto mais contexto você der (serviços usados, região, volume de tráfego, requisitos de disponibilidade, orçamento), melhor o resultado. Se faltar algo, o Kiro pergunta.

> Os prompts de exemplo podem ser escritos em português ou inglês.

## Skills em detalhe

### `wa-review`: revisão Well-Architected
Avalia a carga de trabalho nos 6 pilares (Excelência Operacional, Segurança, Confiabilidade, Eficiência de Performance, Otimização de Custos, Sustentabilidade) e produz um relatório estruturado com achados priorizados e recomendações.
> "Faça uma revisão Well-Architected da minha arquitetura: Lambda + API Gateway + DynamoDB, single-AZ"

### `cost-optimization-audit`: auditoria de custos
Procura desperdício, recursos superdimensionados e modelos de preço melhores (Reserved Instances, Savings Plans, Spot). Consulta os preços unitários na AWS Price List API em vez de citá-los de memória. Preços de Spot e Savings Plans não estão nessa API e aparecem como estimativa.
> "Audite meus custos na AWS e encontre oportunidades de economia"

### `pricing-estimate`: estimativa com link compartilhável
Monta uma estimativa no AWS Pricing Calculator para um ou mais serviços, com suporte a multi-região e itens agrupados. Devolve um link `calculator.aws` que você pode abrir, editar e compartilhar. Os valores em dólar só aparecem se você pedir: o Kiro então lê o custo calculado pela própria AWS (requer Playwright + Chromium).
> "Estime uma arquitetura com 2 instâncias EC2 t3.large, um RDS PostgreSQL Multi-AZ e 500 GB de S3 em us-east-1"

### `architecture-decision-record`: ADRs
Documenta uma decisão com contexto, opções avaliadas, trade-offs e impacto nos pilares do Well-Architected.
> "Crie um ADR comparando Aurora Serverless v2 vs RDS Multi-AZ PostgreSQL"

### `aws-architecture-diagram`: diagramas
Gera um arquivo `.drawio` com ícones oficiais da AWS, limites de grupo e conexões rotuladas. Também cria um guia complementar em markdown com o mesmo nome (por exemplo `serverless-api.drawio` + `serverless-api.md`) descrevendo o fluxo, os serviços e as decisões de design. Suporta modos para público técnico e não técnico, e diagramas 3D/isométricos quando você pedir.
> "Crie um diagrama draw.io para um backend de e-commerce serverless"

### `security-assessment`: segurança
Cobre identidade e acesso, detecção, proteção de infraestrutura, proteção de dados e resposta a incidentes.
> "Avalie a postura de segurança do meu ambiente AWS"

### `reliability-improvement-plan`: confiabilidade
Identifica pontos únicos de falha, avalia a capacidade de recuperação e define um plano em fases com metas de RTO/RPO.
> "Encontre os SPOFs da minha arquitetura e proponha um plano de DR"

### `performance-efficiency`: performance
Revisa seleção de recursos, cache, escalabilidade e monitoramento.
> "Minha API está com latência alta, o que posso otimizar?"

### `migration-readiness`: migração
Avalia dependências, riscos e a melhor estratégia de migração (7 Rs), e propõe um plano.
> "Avalie a prontidão para migrar nosso monolito Java on-prem para a AWS"

### `sustainability-optimization`: sustentabilidade
Identifica formas de reduzir o impacto ambiental (right-sizing, Graviton, serviços gerenciados, utilização).
> "Como posso reduzir a pegada de carbono dessa carga de trabalho?"

### `well-architected-principles`: princípios
Normalmente não é chamada isoladamente. Fornece a base do Well-Architected que as outras skills aplicam em revisões e desenhos.

### `wa-guardrails`: guardrails
Transforma os achados de uma revisão em controles contínuos: checks de IaC no CI (CDK Aspects, cfn-guard, OPA), regras do AWS Config, SCPs e alarmes. Cada controle cita a boa prática do Well-Architected que aplica e é marcado como preventivo ou detectivo. A skill sugere começar em modo de aviso antes de bloquear.
> "Gere guardrails para impedir buckets S3 sem criptografia e bancos sem Multi-AZ no meu projeto Terraform"

## Combinando skills: fluxos de exemplo

**Desenhar um sistema novo**
1. "Crie um diagrama draw.io para ..." → arquitetura visual
2. "Faça uma revisão Well-Architected dessa arquitetura" → achados
3. "Crie um ADR comparando X vs Y" → documenta a decisão principal
4. "Estime o custo com um link do calculator" → orçamento

**Reduzir custos**
1. "Audite meus custos na AWS e encontre oportunidades de economia"
2. "Agora gere uma estimativa antes/depois com um link compartilhável mostrando a economia"

**Planejar uma migração**
1. "Avalie a prontidão para migrar ..."
2. "Crie um ADR para a estratégia escolhida"
3. "Estime o custo do ambiente de destino na AWS"

## Estrutura do repositório

```
aws-architect-utils/
├── plugin.json                              # Manifesto do Power, palavras-chave, autor, licença
├── mcp.json                                 # Configuração dos servidores MCP
├── LICENSE                                  # Licença MIT
├── THIRD_PARTY_NOTICES.md                   # Origem e licenças de material de terceiros
├── README.md                                # Documentação (Português), este arquivo
├── README.en.md                             # Documentação (English)
└── skills/
    ├── wa-review/SKILL.md
    ├── cost-optimization-audit/SKILL.md
    ├── pricing-estimate/SKILL.md
    ├── architecture-decision-record/SKILL.md
    ├── security-assessment/SKILL.md
    ├── reliability-improvement-plan/SKILL.md
    ├── performance-efficiency/SKILL.md
    ├── migration-readiness/SKILL.md
    ├── sustainability-optimization/SKILL.md
    ├── well-architected-principles/SKILL.md
    ├── wa-guardrails/SKILL.md
    └── aws-architecture-diagram/
        ├── SKILL.md
        └── references/                      # Arquivos de referência de ícones AWS para draw.io
            ├── aws-icons-compute.md
            ├── aws-icons-database.md
            ├── aws-icons-integration.md
            ├── aws-icons-networking.md
            ├── aws-icons-storage.md
            ├── aws-icons-security.md
            ├── aws-icons-analytics-ml.md
            ├── aws-icons-iot-migration-devtools.md
            ├── aws-icons-common.md
            ├── aws-icons-3d.md
            └── aws-icons-allied-telesis.md
```

## Solução de problemas

**`npx: command not found`**
O Node.js não está instalado ou não está no PATH. Instale em [nodejs.org](https://nodejs.org) e garanta que o `npx` seja acessível no terminal.

**`uvx: command not found`**
O gerenciador de pacotes `uv` não está instalado. Execute:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
Depois reinicie o terminal para que o `uvx` fique disponível no PATH.

**O MCP de preços retorna erros ou nenhum dado**
O MCP `aws-pricing-api` exige credenciais AWS válidas. Verifique com:
```bash
aws sts get-caller-identity
```
Se falhar, configure as credenciais com `aws configure` ou defina as variáveis `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. Permissões mínimas: `pricing:GetProducts` e `pricing:DescribeServices`.

**A skill não ativa**
Descreva a tarefa de forma mais explícita, usando termos da tabela em [Como a ativação funciona](#como-a-ativação-funciona) (por exemplo "revisão Well-Architected", "estimar custo", "diagrama draw.io"). Confirme também que o Power está instalado no painel Powers.

**A estimativa mostra $0 para um serviço**
Alguns serviços exigem campos além dos marcados como obrigatórios no schema. A skill `pricing-estimate` sempre chama `get_service_fields` primeiro para descobrir a configuração correta. Se você montar estimativas manualmente, faça o mesmo e use `catalog.minimalConfig` como ponto de partida.

**Os ícones do draw.io aparecem quebrados ou invisíveis**
Existem dois padrões de ícone no `mxgraph.aws4`: ícones de nível de serviço exigem `strokeColor=#ffffff`, enquanto ícones de nível de recurso exigem `strokeColor=none`. Misturar os dois quebra os ícones. A skill `aws-architecture-diagram` resolve isso automaticamente por meio dos arquivos de referência de ícones.

## Créditos

Parte deste Power foi adaptada de projetos open source:

- **`aws-architecture-diagram`**: baseada na [aws-architecture-diagram-skill](https://github.com/vidanov/aws-architecture-diagram-skill), de Alexey Vidanov (MIT).
- **Skills Well-Architected** (`wa-review`, skills de pilar, `architecture-decision-record`, `migration-readiness`): partiram do [sample-well-architected-skills-and-steering](https://github.com/aws-samples/sample-well-architected-skills-and-steering) da AWS (MIT-0) e foram reescritas e ampliadas aqui.
- **Servidores MCP**: [sample-aws-pricing-calculator-mcp](https://github.com/aws-samples/sample-aws-pricing-calculator-mcp) e [aws-pricing-mcp-server](https://github.com/awslabs/mcp/tree/main/src/aws-pricing-mcp-server), executados como dependências externas.

Detalhes e textos de licença em [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Licença e autor

Distribuído sob a licença [MIT](LICENSE).
Autor: [João Gaioso](https://github.com/gaioso-blog) · Repositório: <https://github.com/gaioso-blog/aws-architect-utils>
