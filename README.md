# InteligenciaClaude

<a href="https://oliveiracarlosadv.github.io/InteligenciaClaude/"><img src="docs/botao-site.svg" alt="Acessar o site das skills" height="60"></a>

Biblioteca de **skills para o Claude** voltadas à advocacia, à gestão de pessoas e à produção técnica, criadas por **Carlos A. A. Oliveira — OAB/PA 33996**.

Uma skill é um conjunto de instruções em Markdown que ensina o Claude a trabalhar de um jeito específico: como um advogado previdenciarista, como um pesquisador de jurisprudência, como um revisor de textos. Você instala uma vez e o Claude passa a usá-la sempre que o assunto aparecer.

Todas as skills deste repositório estão em **Markdown puro** (`.md`), fáceis de ler, editar e versionar.

---

## ⬇️ Download da versão mais recente

> ### [📦 Baixar todas as skills (.zip)](https://github.com/oliveiracarlosadv/InteligenciaClaude/releases/latest/download/todas-as-skills.zip)
>
> **[Ver a última versão (Release) e baixar uma skill só →](https://github.com/oliveiracarlosadv/InteligenciaClaude/releases/latest)**
>
> O pacote traz **um `.zip` por skill, lado a lado, sem subpastas**. Cada `.zip` contém só o `SKILL.md`, pronto para enviar ao Claude normal ou ao Claude Desktop em **Personalizar → Skills** (um por vez). Os links apontam sempre para o lançamento mais recente. Link de cada skill na [tabela de downloads](docs/02-instalacao.md#baixar-somente-uma-skill).

---

## ⚡ Instalação automática no Claude Code

Instala todas as skills **sem baixar nada manualmente**. Se uma skill **já estiver instalada, ela é pulada**.

**Mac ou Linux** (Terminal):

```bash
curl -fsSL https://raw.githubusercontent.com/oliveiracarlosadv/InteligenciaClaude/main/instalar.sh | bash
```

**Windows** (PowerShell):

```powershell
irm https://raw.githubusercontent.com/oliveiracarlosadv/InteligenciaClaude/main/instalar.ps1 | iex
```

**Ou peça ao próprio Claude Code** (cole na conversa):

```text
Instale as skills do repositório https://github.com/oliveiracarlosadv/InteligenciaClaude rodando: curl -fsSL https://raw.githubusercontent.com/oliveiracarlosadv/InteligenciaClaude/main/instalar.sh | bash
```

As skills vão para `~/.claude/skills/`. Depois, abra uma nova sessão e digite `/skills` para conferir.

> No Claude normal (navegador) e no Claude Desktop, a instalação é pelo menu **Personalizar → Skills** com os `.zip` acima: esses apps não instalam skills por comando.

---

## Skills por área

### ⚖️ Direito Previdenciário

| Skill | Para que serve |
|---|---|
| [AdvogadoPrevidenciarioCAAO](skills/advogadoprevidenciariocaao/) | Aposentadorias, benefícios do INSS, BPC/LOAS, revisões e planejamento previdenciário |

### 👷 Direito do Trabalho e Segurança do Trabalho

| Skill | Para que serve |
|---|---|
| [AdvogadoTrabalhistaCAAO](skills/advogadotrabalhistacaao/) | Consultas trabalhistas, petições, contestações, recursos e compliance |
| [Estagiário Trabalhista](skills/estagiario-trabalhista/) | Reclamação, contestação, incidentes e recursos, com cada tópico em fato, fundamento e pedido. **[Conheça a página](https://oliveiracarlosadv.github.io/InteligenciaClaude/estagiario-trabalhista/)** |
| [especialista-escala-5x2](skills/especialista-escala-5x2/) | Montagem, validação e cálculo de escalas de trabalho 5x2 |
| [SSTSEMSTSegPrev_CAAO](skills/sstsemstsegprev-caao/) | Segurança e Saúde no Trabalho, NRs e investigação de acidentes |

### 💰 Direito Tributário

| Skill | Para que serve |
|---|---|
| [AdvogadoTributaristaCAAO](skills/advogadotributaristacaao/) | Planejamento tributário, execução fiscal, autos de infração e créditos |

### 📜 Direito Civil e Processual Civil

| Skill | Para que serve |
|---|---|
| [CIVILISTA_CAAO](skills/civilista-caao/) | Contratos, responsabilidade civil, família, sucessões, execução e recursos |

### 🔒 Direito Penal e Processual Penal

| Skill | Para que serve |
|---|---|
| [Especialista em Direito Criminal](skills/especialista-em-direito-criminal/) | Todas as peças da advocacia criminal: HC, liberdade, resposta à acusação, recursos, revisão criminal e execução penal |

### 🏛️ Direito Administrativo e Servidor Público

| Skill | Para que serve |
|---|---|
| [CAAO_DireitoServidorPublicoPA](skills/caao-direitoservidorpublicopa/) | Direitos de servidores de Belém e do Estado do Pará |

### 🧰 Atuação jurídica geral

| Skill | Para que serve |
|---|---|
| [AssistenteJuridicoCompletoCAAO](skills/assistentejuridicocompletocaao/) | Peças, cálculos, análise processual e revisão em qualquer área |

### 🔎 Pesquisa de leis e jurisprudência

| Skill | Para que serve |
|---|---|
| [JurisprudenciaLeisBRCAAO](skills/jurisprudencialeisbrcaao/) | Leis e jurisprudência só em fontes oficiais, com número e link |
| [JurisprudenciaSearchPro_CAAO](skills/jurisprudenciasearchpro-caao/) | Busca de jurisprudência no TJPA, TRT8, TRF, STJ, STF e TST |

### 📱 Marketing jurídico e redes sociais

| Skill | Para que serve |
|---|---|
| [Social Media para ADVs](skills/social-media-para-advs/) | Post completo para Instagram: arte, legenda, CTA ético e prompt de imagem |

### ✍️ Escrita acadêmica, revisão e respostas

| Skill | Para que serve |
|---|---|
| [EscritaHumanaCAAO](skills/escritahumanacaao/) | Texto natural, gramática correta e formatação ABNT |
| [Orientador de Artigos](skills/orientador-de-artigos/) | Artigos e trabalhos acadêmicos originais, com fontes verificáveis, ABNT e LaTeX |
| [RevisaoTecnicaArtigosQuimicaEN](skills/revisaotecnicaartigosquimicaen/) | Revisão de artigos científicos de Química em português e inglês |
| [resposta-objetiva](skills/resposta-objetiva/) | Respostas curtíssimas, sempre no formato `Pergunta: - "Resposta"` |

### 🛠️ Criação de skills

| Skill | Para que serve |
|---|---|
| [gerador-de-skills-juridicas](skills/gerador-de-skills-juridicas/) | Cria novas skills: pergunta tipo, objetivo e área e entrega um `SKILL.md` pronto em 11 partes |

Detalhes de cada uma no [Catálogo](docs/06-catalogo.md).

---

## Começo rápido

**Quero só uma skill:** baixe o `.zip` pronto dela na [tabela de downloads](docs/02-instalacao.md#baixar-somente-uma-skill) e envie ao Claude.

**No Claude Code, todas de uma vez:** use a [instalação automática](#-instalação-automática-no-claude-code).

**No Claude normal (claude.ai) ou no Claude Desktop:** ligue a execução de código em **Configurações → Capacidades** e envie o `.zip` em **Personalizar → Skills → + → Criar skill → Enviar uma skill**.

O passo a passo completo está em [Instalação](docs/02-instalacao.md).

---

## Manual

1. [Como funciona](docs/01-como-funciona.md): o que é uma skill e como o Claude decide usá-la
2. [Instalação](docs/02-instalacao.md): Claude normal (navegador), Claude Desktop e Claude Code
3. [Como usar](docs/03-como-usar.md): ativar, pedir documentos e boas práticas
4. [Criar ou editar uma skill](docs/04-criar-skill.md): estrutura, regras e publicação aqui
5. [Padrão CAAO](docs/05-padrao-caao.md): cabeçalho, rodapé e identidade dos documentos
6. [Catálogo](docs/06-catalogo.md): o que cada skill faz e exemplos de pedido
7. [Perguntas frequentes](docs/07-perguntas-frequentes.md)

Também: [modelo de skill](templates/SKILL-modelo.md) · [histórico de mudanças](CHANGELOG.md)

---

## Estrutura do repositório

```
InteligenciaClaude/
├── README.md              ← esta página (Sobre)
├── CHANGELOG.md           ← histórico de versões
├── instalar.sh            ← instalação automática (Mac/Linux)
├── instalar.ps1           ← instalação automática (Windows)
├── docs/                  ← manual completo
├── scripts/
│   ├── empacotar.sh       ← gera os .zip de cada skill
│   └── backup.sh          ← backup local (.zip + histórico Git)
├── templates/
│   └── SKILL-modelo.md    ← ponto de partida para novas skills
└── skills/
    └── <nome-da-skill>/
        ├── SKILL.md       ← instruções que o Claude lê
        └── README.md      ← apresentação para pessoas
```

---

## Aviso importante

As skills são **ferramentas de apoio**. Elas produzem rascunhos, pesquisas e orientações, mas **não substituem a análise do advogado responsável**. Confira prazos, valores, leis e jurisprudência nas fontes oficiais antes de protocolar ou enviar qualquer documento.

Nunca coloque dados de clientes (nomes, CPF, processos) dentro dos arquivos das skills: este repositório é público.

---

## Autor

**Carlos A. A. Oliveira** — OAB/PA 33996
Instagram: [@oliveiraCarlosADV](https://www.instagram.com/oliveiracarlosadv) · Site: http://www.oliveiracarlos.adv.br

## Licença

Conteúdo licenciado sob a [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](LICENSE) — © 2026 Carlos Alexandre Albuquerque Oliveira. Você pode compartilhar e adaptar, inclusive para fins comerciais, desde que dê o crédito: **Carlos Alexandre Albuquerque Oliveira** (com link para este repositório e para a licença) e indique se houve alterações.

O nome, a marca e o logotipo do projeto **não** estão incluídos na licença e não podem ser usados para sugerir endosso ou vínculo sem autorização.
