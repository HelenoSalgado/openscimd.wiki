# 🛠️ CLI openscimd — Referência de Comandos

O **OpenSciMD** conta com uma CLI completa em Python construída sobre o `typer` e gerenciada através do `uv`. Toda a execução ocorre de forma isolada, sem necessidade de instalar pacotes globalmente no sistema operacional.

---

## ⚡ Inicialização Rápida

```bash
# Sincroniza o ambiente virtual e baixa todas as dependências
uv sync

# Exibe a lista completa de comandos disponíveis
uv run openscimd --help
```

---

## 🧭 Comandos por Categoria

### 1. 🔍 Validação e Integridade

```bash
# Valida o esquema YAML, chaves obrigatórias e taxonomia de categorias
uv run openscimd validate

# Executa a suíte de testes automatizados do projeto
uv run pytest
```

> [!NOTE]
> O validador confere se as disciplinas utilizadas em `categories` pertencem à lista canônica pré-aprovada e se nenhum artigo contém campos obrigatórios vazios.

---

### 2. 📄 Ingestão e Processamento de Documentos (SalopDoc)

```bash
# Converte um PDF individual para Markdown limpo com reflow inteligente
uv run openscimd import-pdf data/raw/artigo.pdf -o data/draft/artigo.md

# Processa em lote todos os PDFs presentes na pasta data/raw/
uv run openscimd batch-import

# Converte HTML legado para Markdown estruturado
uv run openscimd html-to-md documento.html -o documento.md
```

---

### 3. ✍️ Saneamento Editorial e Tipografia

```bash
# Revisor ortográfico de alta performance com dicionário curado e Hunspell
uv run openscimd review content/books/autor/livro.md

# Normaliza aspas (“ ”), travessões (—) e pontuações
uv run openscimd clean-md content/books/autor/livro.md

# Converte numerais em versículos bíblicos sobrescritos (ex: 16 -> ¹⁶)
uv run openscimd verses content/books/autor/livro.md

# Padroniza referências e citações das Escrituras
uv run openscimd normalize-refs content/books/autor/livro.md

# Monta um livro canônico unificado a partir de seções/capítulos modulares
uv run openscimd assemble-book content/books/autor/obra-modular/
```

---

### 4. 🎨 Geração de Capas e Assets

```bash
# Gera capas responsivas otimizadas em WebP (mobile, tablet, desktop)
uv run openscimd build-covers

# Injeta tipografia vetorial profissional sobre capas brutas
uv run openscimd inject-text

# Gera arte conceitual de capa via IA integrada com tipografia
uv run openscimd ai-cover
```

---

### 5. 📦 Formatos de Exportação e Distribuição

<details>
<summary><b>📖 Clique aqui para ver os comandos de exportação (EPUB, PDF, KDP Print)</b></summary>

```bash
# Converte um Markdown para EPUB 3 editorial
uv run openscimd epub content/books/autor/livro.md

# Valida conformidade técnica do EPUB para Amazon (Send to Kindle / KDP)
uv run openscimd validate-kindle dist/livro.epub

# Exporta PDF com diagramação e paleta oficial do leitor LeiaME
uv run openscimd export-pdf content/articles/artigo.md

# Compila livro pronto para impressão sob demanda (Amazon KDP)
# Miolo padrão 14x21cm + Capa aberta com cálculo automático de lombada
uv run openscimd print content/books/autor/livro.md
```
</details>

---

### 6. 🔎 Motor de Busca Local (RAG & SQLite FTS5)

```bash
# Compila o banco de dados vetorial/textual SQLite com FTS5 a partir do acervo
uv run openscimd build-rag

# Executa busca semântico-textual BM25 com snippets e caminhos de arquivo
uv run openscimd search-rag "justificação pela fé"
```
