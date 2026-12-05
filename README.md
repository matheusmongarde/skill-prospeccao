<p align="center"><a href="#bugs-e-prs"><img src="https://img.shields.io/badge/%F0%9F%90%9E%20Bugs%20e%20PRs-leia%20antes%20de%20abrir-ef4444?style=for-the-badge" alt="Bugs e PRs: leia antes de abrir"></a></p>

# Skill Prospecção & Vendas (Multi-Canal)

> **O preço deste repositório é simples:**
> Siga o meu X pessoal **[@mongarde_](https://x.com/mongarde_)** e cadastre o seu projeto no ranking do **[mamaevireidev.com.br](https://mamaevireidev.com.br)**.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Playbook operacional completo para transformar qualquer agente de IA (OpenBot, Claude Code, Codex, Cursor ou runtime próprio) em um **operador comercial sênior** de ponta a ponta.

Funciona para **qualquer produto ou serviço** (SaaS, software sob medida, agência, consultoria, profissionais liberais, indústria, comércio B2B, serviços locais) e em **qualquer canal** (**WhatsApp, LinkedIn, E-mail Frio e Direct**).

---

## O Que Vem no Pacote

| Ordem | Skill | Função na Operação |
| :--- | :--- | :--- |
| `01` | [01-prospeccao-fria](skills/01-prospeccao-fria/SKILL.md) | Mapeamento de lacuna real, priorização de fila (A/B/C) e primeira abordagem sem pitch por canal (WhatsApp, LinkedIn, E-mail, Direct) |
| `02` | [02-pesquisa-de-lead](skills/02-pesquisa-de-lead/SKILL.md) | Dossiê público em 5 minutos antes de abordar, sinais de momento (triggers), mapeamento de decisor e regra anti-achismo |
| `03` | [03-negociacao-whatsapp](skills/03-negociacao-whatsapp/SKILL.md) | Condução consultiva em 5 etapas (Entrega de Valor, Diagnóstico NEPQ, Visualização, Empilhamento de Valor e Fechamento com Reversão de Risco) |
| `04` | [04-quebra-de-objecoes](skills/04-quebra-de-objecoes/SKILL.md) | Filtro entre dúvida real e "não" definitivo + Fórmula C.D.D. aplicada a 12 objeções reais de venda |
| `05` | [05-follow-up-e-reconquista](skills/05-follow-up-e-reconquista/SKILL.md) | Cadência multi-canal de 3 toques sem parecer cobrança, trava de 30 dias e protocolo de reconquista (60 a 90+ dias) |
| `06` | [06-lista-negra-e-governanca](skills/06-lista-negra-e-governanca/SKILL.md) | **Ordem direta ao agente:** Lista Negra de Jargões (35+ termos banidos), Lista Negra de Contatos (opt-out definitivo), filtro de bots e autópsia pós-perda |
| `07` | [07-psicologia-por-perfil](skills/07-psicologia-por-perfil/SKILL.md) | Comportamento avançado por perfil: usuário final (pessoas idosas/leigas e sites complicados) + decisor (engenheiro, arquiteto, designer, psicólogo, médico, advogado, gestor) |
| `08` | [08-arquitetura-operacao-24-7](skills/08-arquitetura-operacao-24-7/SKILL.md) | Blueprint técnico completo: CRM/banco, API em 5 endpoints, workers 24/7, aquecimento de chip em grupos, limites anti-banimento e logs de conversão |

---

## Como Plugar na Sua Operação em 3 Minutos

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/matheusmongarde/skill-prospeccao.git
   ```
2. **Copie a pasta `skills/`** para o diretório de skills do seu agente ou carregue os arquivos `SKILL.md` no prompt de sistema / contexto do projeto.
3. **Preencha o bloco de configuração** dentro de [`skills/06-lista-negra-e-governanca/SKILL.md`](skills/06-lista-negra-e-governanca/SKILL.md) com a sua oferta, ticket médio, canais ativos, nicho-alvo, região bloqueada e teto diário.
4. **Rode com governança:** o agente já nasce instruído a varrer jargões proibidos, checar lista negra antes de cada envio, nunca vender na primeira mensagem e parar imediatamente no primeiro "não".

---

## A Skill é Apenas um Norte (Como Evoluir na Prática)

Nenhuma skill pronta substitui o campo de batalha. **Este repositório é um norte operacional, não uma camisa de força.**

Cada mercado, ticket e região responde de um jeito. O que separa quem fecha venda de quem só dispara mensagem é o **ciclo contínuo de melhoria**:

1. **Rode com o norte inicial:** comece seguindo as 7 skills para não errar o básico (zero venda na 1ª mensagem, zero jargão, respeito à lista negra).
2. **Meça onde a conversa trava:** a cada 10 a 20 abordagens, olhe o histórico real e identifique o gargalo (ninguém respondeu à abertura? travaram depois do preço? sumiram após a prévia?).
3. **Faça a autópsia de cada perda:** anote qual frase sua gerou silêncio ou objeção e qual perfil de cliente reagiu melhor (use o checklist da skill `06` e o mapa da skill `07`).
4. **Atualize a própria skill:** reescreva as aberturas, troque perguntas fracas por perguntas que geraram resposta e adicione novas objeções reais que aparecerem no seu nicho.

Quanto mais você ajusta as skills com base nas suas conversas reais, mais afiado o seu agente fica.

---

## Regras Inegociáveis de Operação

1. **Proibido parecer robô:** zero jargão de marketing, zero textão na abertura, zero travessão artificial e zero bajulação.
2. **Zero venda no primeiro toque:** a primeira mensagem abre conversa com base em um fato público real; oferta só entra depois que o lead responde e confirma a dor.
3. **Lista negra é lei:** pediu para sair ou disse não, bloqueio imediato e permanente em todos os canais.
4. **Melhore após cada perda:** toda conversa perdida gera revisão de causa raiz para ajustar a abordagem antes da próxima leva.

## Licença

Distribuído sob a licença **MIT**. Veja [LICENSE](LICENSE) para mais detalhes.

## Bugs e PRs

**Este projeto é de vocês.** O código está inteiro aqui, de graça. Baixe, modifique, adapte para o seu cliente, venda, monte sua empresa em cima dele e vá ganhar dinheiro. Sério, fique à vontade: foi para isso que ele foi aberto.

**Não aceitamos Pull Requests.** 🙏 Não é falta de humildade: PR foge do escopo do projeto e atrapalha o desenvolvimento local. Quer algo diferente? Faça um fork e deixe do seu jeito. Os Pull Requests estão desligados neste repositório.

**Achou um bug ou um problema?** Abra uma [issue](../../issues) contando o que aconteceu e como reproduzir. A gente vai ter o maior prazer do mundo em corrigir. 💚

**Não colocamos empresas comerciais nos nossos projetos.** Todas as funções são grátis, 0800, para todo mundo. Integração, patrocínio ou serviço pago de terceiro não entra, nem por PR nem por issue.

**Bots abrindo PR e issue automática:** economizem seus tokens. Vão ser fechados sem leitura. 😄
