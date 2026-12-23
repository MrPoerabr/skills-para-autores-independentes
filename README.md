# Skills for Independent Authors / Skills para Autores Independentes

**English** · [Português](#português)

Open-source project by Fábio R. Cardoso to help independent authors publish and promote their books at zero cost, with free skills and workflows. It is built for independent authors anywhere — not only Brazilians. The skills work in **English and Portuguese**, and the patterns are **adaptable to any language**: keep the structure, and adapt the examples and language patterns to the author's own language. Portuguese (PT-BR) examples are kept in the skills as labeled examples.

The skills use the open `SKILL.md` format (`name` + `description` frontmatter), compatible with **Codex, Gemini, Claude Code, and Cursor**.

## Skill index

| Skill | What it does |
|---|---|
| [`escritor-profissional`](skills/escritor-profissional/SKILL.md) | Senior literary editing + best-seller analysis + continuity check (ages, dates, clue/victim count, who knows what in each scene, cover vs. text) + humanized prose. Always separates N1 objective error, N2 literary improvement, and N3 narrative change; never invents scenes/facts and preserves the author's voice. |
| [`match-my-writing-style`](skills/match-my-writing-style/SKILL.md) | Writing and rewriting that keeps the author's natural tone and register in messages, emails, posts, captions, and documents, with a factual lock (names, numbers, and links untouched). |
| [`skill-creator-elite`](skills/skill-creator-elite/SKILL.md) | Guide to creating, structuring, and optimizing new `SKILL.md` skills: anatomy, frontmatter, verifiable steps, safety locks, context economy, and testing. |
| [`humanizer-pt-br`](skills/humanizer-pt-br/README.md) | Reference to the open-source [vinicq/humanizer](https://github.com/vinicq/humanizer.git) project (MIT license), the study base for the humanization principles applied in the skills above. |

## How to install and use

Clone the repository:

```bash
git clone https://github.com/MrPoerabr/skills-para-autores-independentes.git
```

### Codex

Copy the folder of the skill you want into your Codex skills directory (for example, `~/.codex/skills/`), or point Codex to this repository's `skills/` folder, following the documentation for your version. Then ask in natural language, for example: "use the escritor-profissional skill to review this chapter, separating N1, N2, and N3".

### Gemini

Copy the skill folder into the skills directory configured in your Gemini environment, or attach the `SKILL.md` file as instruction/context for the conversation. Example request: "follow the match-my-writing-style skill and rewrite this message in my tone, without changing any fact".

### Claude Code and Cursor

The same `SKILL.md` format is read by Claude Code and Cursor: copy the skill folder into the agent's skills directory (for example, `.claude/skills/` in your project) and invoke it by name or by describing the task.

> Tip: one skill per task. A clear description of when to use it is what makes the agent call the right skill at the right time — see `skill-creator-elite`.

## Languages

- The skills work in English and Portuguese out of the box.
- They are adaptable to any language: translate the instructions, and replace the labeled PT-BR examples and patterns (connectors, inflated vocabulary, dialogue habits) with the equivalents in the author's language.
- When you adapt a skill, keep the structure and the safety locks — especially the factual lock and the N1/N2/N3 separation.

## Goal

Bring together reusable tools, skills, documentation, and workflows for authors who publish independently and have no budget for editorial services, automation, or video production. The project is just starting and will be built in the open, with community contributions.

## What this project aims to offer

- Skills and workflows for organic book promotion.
- A Reels workflow with a duplicated draft for review before publishing.
- Organizing a pre-launch list of interested readers.
- Free audiobook workflows.
- Review and QA of texts, pages, covers, descriptions, and promotional material.
- Documentation in English and Portuguese, accessible to beginners.

## Project rules

- Zero cost for the author whenever possible.
- No spam.
- No buying followers, reviews, or artificial engagement.
- Respect for readers, platforms, and copyright.
- Transparency about what is automated and what needs human review.
- No promises of sales, reach, or results.

## How to contribute

Contributions are welcome: open an issue with suggestions, documentation fixes, skill ideas, or usage reports. Pull requests with documentation improvements, examples, and workflows are also welcome. Contributions in English or Portuguese are both fine; please avoid promising sales or reach results.

## License

MIT. See the LICENSE file. The `humanizer-pt-br` reference points to vinicq's project, also MIT; keep the original author's credit when using it.

---

<a id="português"></a>

# Português

Projeto open source de Fábio R. Cardoso para ajudar autores independentes a publicar e divulgar livros sem custo, com skills e fluxos gratuitos. É feito para autores independentes de qualquer lugar — não só brasileiros. As skills funcionam em **inglês e português**, e os padrões são **adaptáveis para qualquer língua**: mantenha a estrutura e adapte os exemplos e padrões de linguagem ao idioma do autor. Os exemplos em português (PT-BR) ficam nas skills como exemplos identificados.

As skills usam o formato aberto `SKILL.md` (frontmatter `name` + `description`), compatível com **Codex, Gemini, Claude Code e Cursor**.

## Índice de skills

| Skill | O que faz |
|---|---|
| [`escritor-profissional`](skills/escritor-profissional/SKILL.md) | Edição literária sênior + análise de best-seller + verificação de continuidade (idades, datas, contagem de pistas/vítimas, quem sabe o quê em cada cena, capa x texto) + prosa humanizada. Separa sempre N1 erro objetivo, N2 melhoria literária e N3 mudança narrativa; nunca inventa cenas/fatos e preserva a voz autoral. |
| [`match-my-writing-style`](skills/match-my-writing-style/SKILL.md) | Redação e reescrita mantendo o tom e o registro natural do autor em mensagens, e-mails, posts, legendas e documentos, com trava factual (nomes, números e links intactos). |
| [`skill-creator-elite`](skills/skill-creator-elite/SKILL.md) | Guia para criar, estruturar e otimizar novas skills `SKILL.md`: anatomia, frontmatter, passos verificáveis, travas de segurança, economia de contexto e testes. |
| [`humanizer-pt-br`](skills/humanizer-pt-br/README.md) | Referência ao projeto aberto [vinicq/humanizer](https://github.com/vinicq/humanizer.git) (licença MIT), base de estudo dos princípios de humanização aplicados nas skills acima. |

## Como instalar e usar

Clone o repositório:

```bash
git clone https://github.com/MrPoerabr/skills-para-autores-independentes.git
```

### Codex

Copie a pasta da skill desejada para o diretório de skills do Codex (por exemplo, `~/.codex/skills/`) ou aponte o Codex para a pasta `skills/` deste repositório, conforme a documentação da sua versão. Depois peça em linguagem natural, por exemplo: "use a skill escritor-profissional para revisar este capítulo, separando N1, N2 e N3".

### Gemini

Copie a pasta da skill para o diretório de skills configurado no seu ambiente Gemini ou anexe o arquivo `SKILL.md` como instrução/contexto da conversa. Exemplo de pedido: "siga a skill match-my-writing-style e reescreva esta mensagem no meu tom, sem mudar nenhum fato".

### Claude Code e Cursor

O mesmo formato `SKILL.md` é lido por Claude Code e Cursor: copie a pasta da skill para o diretório de skills do agente (por exemplo, `.claude/skills/` no projeto) e invoque pelo nome ou descrevendo a tarefa.

> Dica: uma skill por tarefa. Descrição clara de quando usar é o que faz o agente chamar a skill certa na hora certa — veja `skill-creator-elite`.

## Idiomas

- As skills funcionam em inglês e português direto da caixa.
- São adaptáveis para qualquer língua: traduza as instruções e troque os exemplos e padrões identificados em PT-BR (conectivos, vocabulário inflado, hábitos de diálogo) pelos equivalentes no idioma do autor.
- Ao adaptar uma skill, mantenha a estrutura e as travas de segurança — principalmente a trava factual e a separação N1/N2/N3.

## Objetivo

Reunir ferramentas, skills, documentação e fluxos de trabalho reutilizáveis para autores que publicam de forma independente e não têm orçamento para serviços editoriais, automação ou produção de vídeo. O projeto está no início e será construído de forma aberta, com contribuições da comunidade.

## O que este projeto pretende oferecer

- Skills e fluxos de divulgação orgânica para livros independentes.
- Fluxo de Reels com rascunho duplicado para revisão antes da publicação.
- Organização de pré-lista de leitores interessados.
- Fluxos para audiolivro gratuito.
- Revisão e QA de textos, páginas, capas, descrições e materiais de divulgação.
- Documentação em inglês e português, acessível para quem está começando.

## Regras do projeto

- Custo zero para o autor sempre que possível.
- Sem spam.
- Sem comprar seguidores, avaliações ou engajamento artificial.
- Respeito aos leitores, às plataformas e aos direitos autorais.
- Transparência sobre o que é automatizado e o que precisa de revisão humana.
- Sem promessas de venda, alcance ou resultado.

## Como contribuir

Contribuições são bem-vindas: abra uma issue com sugestões, correções de documentação, ideias de skills ou relatos de uso. Pull requests com melhorias de documentação, exemplos e fluxos também são bem-vindos. Contribuições em inglês ou português servem; evite prometer resultados de vendas ou alcance.

## Licença

MIT. Veja o arquivo LICENSE. A referência `humanizer-pt-br` aponta para o projeto de vinicq, também MIT; mantenha os créditos do autor original ao usá-lo.
