# CCBEU Guarapuava — Claude Workspace

Workspace de automação e produção de conteúdo com Claude Code para o CCBEU Guarapuava.

## Estrutura do Projeto

```
ccbeu-claude/
├── .claude/
│   ├── skills/        # Skills customizadas para o projeto
│   ├── context/       # Arquivos de contexto (brand voice, ICPs, etc.)
│   └── hooks/         # Hooks de automação (pre/post tool)
├── docs/              # Documentação interna e guias de uso
├── prompts/
│   ├── templates/     # Templates de prompt reutilizáveis
│   └── examples/      # Exemplos de prompts com bons resultados
└── assets/            # Imagens, logos e materiais de marca
```

## Skills Disponíveis

As skills ficam em `.claude/skills/` e são carregadas automaticamente pelo Claude Code.
Para usar uma skill, digite `/nome-da-skill` no chat.

| Skill | Descrição |
|-------|-----------|
| `brand-voice-extractor` | Extrai o tom de voz e estilo de comunicação da marca |
| `icp-persona-builder` | Cria personas detalhadas do aluno/cliente ideal |
| `review` | Revisão de pull request |
| `security-review` | Revisão de segurança das mudanças pendentes |

## Contexto da Instituição

**CCBEU Guarapuava** é uma escola de idiomas localizada em Guarapuava, PR.
Contato: renato@ccbeuguarapuava.com.br

### Como usar o contexto

Arquivos em `.claude/context/` são referenciados nos prompts para garantir consistência.
Exemplos:
- `brand-voice.md` — tom de voz e estilo da marca
- `personas.md` — perfis de alunos ideais
- `ofertas.md` — cursos e modalidades disponíveis

## Como Começar

1. Abra este workspace no Claude Code: `claude` na raiz do projeto
2. Use `/init` para gerar o `CLAUDE.md` com documentação do projeto
3. Adicione arquivos de contexto em `.claude/context/`
4. Crie templates de prompt em `prompts/templates/`

## Fluxos Principais

- **Conteúdo para redes sociais** — use templates em `prompts/templates/` + brand voice
- **Campanhas de matrícula** — combine ICP personas + ofertas + Google/Meta ad scrapers
- **Vídeos com HeyGen** — use a skill HeyGen integrada para criar vídeos institucionais
