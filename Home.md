# 🎓 Bem-vindo à Wiki do OpenSciMD

O **OpenSciMD** é uma iniciativa aberta e colaborativa voltada à curadoria, normalização, preservação e disponibilização de artigos científicos e livros clássicos em formato Markdown para o ecossistema de leitura **LeiaME**.

O projeto alia o **rigor filológico e editorial** à **engenharia de software moderna**, disponibilizando uma CLI unificada em Python (`openscimd`) com motor de reflow tipográfico (SalopDoc), geração automatizada de capas, validação semântica e suporte a múltiplos formatos de distribuição (Markdown, EPUB 3, PDF Editorial e KDP Print).

---

## 🗺️ Mapa de Navegação da Wiki

Para navegar de forma rápida e objetiva pela documentação do projeto:

| Seção | O que você encontrará |
| :--- | :--- |
| 📖 **[[Guia do Colaborador|Guia-do-Colaborador]]** | Passo a passo para propor revisões, adicionar novos artigos ou livros ao acervo. |
| 🛠️ **[[CLI e Automação|CLI-openscimd]]** | Guia de referência dos comandos da CLI `openscimd` (importação, validação, capas, EPUB). |
| 🏷️ **[[Diretrizes de Metadados|Diretrizes-de-Metadados]]** | Padrões de cabeçalho YAML, catálogo MDC e o Princípio de Separação de Categorias. |
| ✍️ **[[Padrão Editorial e Aparato Crítico|Padrao-Editorial-e-Aparato-Critico]]** | Convenções de notas de rodapé (`[^nt1]`, `[^ne1]`), paginação canônica e referências. |

---

## 🏛️ Pilares Fundamentais

1. **Fidelidade às Fontes Originais:**
   Obras clássicas e tratados históricos preservam a integridade textual e a correspondência filológica com as melhores edições de referência, evitando anacronismos ou cortes indevidos.

2. **Separação Limpa de Conteúdo e Visualização:**
   Todo o acervo é armazenado em Markdown puro com metadados estruturados em YAML Frontmatter. O mesmo arquivo-fonte serve para leitura em tela no **LeiaME**, publicação em EPUB para Kindle ou impressão sob demanda (Amazon KDP).

3. **Engenharia Determinística e Sem Gambiarras:**
   Ferramental gerenciado via `uv`, tipagem estrita, suíte completa de testes automatizados e automação de índice via GitHub Actions.

---

## 🚀 Status e Canais de Comunicação

- **Acervo Atual:** Artigos e livros distribuídos em `content/articles/` e `content/books/`.
- **Discussões & Ideias:** Participe no [GitHub Discussions](https://github.com/HelenoSalgado/openscimd/discussions) para propor novos livros ou debater edições.
- **Correções e Bugs:** Abra uma [Issue](https://github.com/HelenoSalgado/openscimd/issues/new/choose) utilizando os modelos estruturados do repositório.
