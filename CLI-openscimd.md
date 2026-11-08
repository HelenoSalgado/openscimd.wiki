# 🛠️ CLI openscimd — Referência de Comandos

O ferramental do projeto é centralizado no comando unificado `openscimd`, gerenciado via `uv`. Não é necessário instalar dependências no sistema operacional: o ambiente virtual é provisionado isoladamente.

---

## ⚡ Preparação do Ambiente

```bash
# Sincronizar o ambiente e instalar dependências
uv sync

# Listar todos os comandos disponíveis
uv run openscimd --help
```

---

## 📋 Principais Comandos

### 1. Validação e Qualidade
* **`uv run openscimd validate`**
  Varre todos os artigos e livros para garantir que o frontmatter YAML está íntegro, que as categorias seguem a lista pré-aprovada e que não há campos obrigatórios ausentes.
* **`uv run openscimd review <caminho>`**
  Revisor ortográfico e de arcaísmos de alta performance com dicionário curado acadêmico e Hunspell `pt_BR`.

### 2. Ingestão e Processamento Tipográfico (SalopDoc)
* **`uv run openscimd import-pdf <arquivo.pdf> -o <saida.md>`**
  Converte um documento PDF em Markdown limpo com reflow semântico, eliminação de hifenização de quebra de linha e detecção de notas de rodapé.
* **`uv run openscimd batch-import`**
  Processa automaticamente todos os arquivos PDF presentes na pasta `data/raw/`.
* **`uv run openscimd clean-md <arquivo.md>`**
  Normaliza pontuações, aspas tipográficas (`“` e `”`), travessões (`—`) e alinha cabeçalhos.
* **`uv run openscimd verses <arquivo.md>`**
  Converte numeração de início de linha em versículos sobrescritos para textos canônicos.
* **`uv run openscimd normalize-refs <arquivo.md>`**
  Padroniza referências bíblicas via expressão regular (ex: unificando `3:16` para notação padrão).

### 3. Automação de Capas e Imagens
* **`uv run openscimd build-covers`**
  Redimensiona e gera as três versões responsivas de capas (`mobile`, `tablet` e `desktop`) em formato otimizado WebP.
* **`uv run openscimd inject-text`**
  Aplica injeção tipográfica vetorial avançada (título, autor, logotipo) sobre capas brutas.
* **`uv run openscimd ai-cover`**
  Gera uma arte de capa conceitual utilizando modelos generativos integrada à tipografia vetorial.

### 4. Exportação Editorial
* **`uv run openscimd epub <arquivo.md>`**
  Compila o Markdown em um arquivo **EPUB 3** estritamente compatível com leitores modernos e e-readers.
* **`uv run openscimd validate-kindle <arquivo.epub>`**
  Valida a conformidade técnica para envio à Amazon (Send to Kindle / KDP).
* **`uv run openscimd export-pdf <arquivo.md>`**
  Compila um PDF com diagramação editorial refinada e paleta do ecossistema LeiaME.
* **`uv run openscimd print <arquivo.md>`**
  Gera os PDFs prontos para impressão sob demanda na Amazon KDP (Miolo padrão 14x21cm + Capa aberta com cálculo automático de lombada).

### 5. Motor RAG & Busca Local
* **`uv run openscimd build-rag`**
  Compila o banco de dados SQLite local com extensão FTS5 a partir de todos os livros e artigos.
* **`uv run openscimd search-rag "<termo>"`**
  Executa busca textual semântica com classificação BM25, retornando snippets exatos e os arquivos-fonte.
