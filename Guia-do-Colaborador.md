# 🤝 Guia do Colaborador

O acervo do **OpenSciMD** cresce através do trabalho colaborativo de leitores, tradutores, revisores e desenvolvedores. Este guia orienta como introduzir novo conteúdo ou corrigir obras existentes.

---

## 📂 Estrutura de Pastas do Acervo

* `content/articles/`: Artigos acadêmicos normalizados em subpastas por periódico/volume ou avulsos (ex: `fides-reformata/vol-1/...`).
* `content/books/`: Livros completos divididos por autor (ex: `agostinho/`, `platao/`, `petrus-ramus/`).
* `data/raw/`: Fila de PDFs originais baixados para ingestão local.
* `data/draft/`: Rascunhos de Markdown gerados pelo conversor SalopDoc aguardando saneamento.
* `data/review/`: Fila de revisão colaborativa e verificação de fidelidade.
* `assets/covers/`: Capas oficiais dos artigos e livros (subdivididas em `mobile/`, `tablet/`, `desktop/`).
* `assets/sources/`: PDFs e documentos-fonte originais preservados para consulta.

---

## 📥 Como Adicionar Novo Conteúdo

### Método 1: Conversão Automática de PDF (Motor SalopDoc)

Se você possui um artigo ou tratado em PDF:

1. Coloque o PDF em `data/raw/` (ex: `data/raw/meu-artigo.pdf`).
2. Execute a extração tipográfica:
   ```bash
   uv run openscimd import-pdf data/raw/meu-artigo.pdf -o data/draft/meu-artigo.md
   ```
   *(Ou utilize `uv run openscimd batch-import` para processar todos os PDFs da pasta `data/raw/` de uma só vez).*
3. O SalopDoc extrairá o texto com reflow inteligente, notas de rodapé normalizadas e cabeçalho YAML preliminar.
4. Mova o arquivo para `data/review/` ou para `content/` após a conferência e correção ortográfica.

---

### Método 2: Inclusão Manual em Markdown

Se você já possui o texto digitado ou traduzido:

1. Crie o arquivo em `content/articles/<periodico>/<volume>/<slug-do-titulo>.md` ou `content/books/<autor>/<slug-do-titulo>.md`.
2. O nome do arquivo deve ser sempre em minúsculas com hífen (slug).
3. Insira o cabeçalho YAML obrigatório no topo do arquivo (consulte [[Diretrizes de Metadados|Diretrizes-de-Metadados]]).
4. Valide a conformidade estrutural executando:
   ```bash
   uv run openscimd validate
   ```

---

## ✏️ Como Corrigir Erros em Obras Já Existentes

Se você encontrou um erro ortográfico, quebra de OCR ou divergência com o original:

* **Sem Git (Via Navegador):** Abra uma [Issue de Revisão Textual](https://github.com/HelenoSalgado/openscimd/issues/new?template=revisao_textual.yml) citando o **título da obra** e o **parágrafo completo com o erro**.
* **Com Git (Via Pull Request):**
  1. Crie um branch: `git checkout -b fix/correcao-cap-3-o-peregrino`.
  2. Faça a alteração pontual no arquivo `.md`.
  3. Mantenha commits atômicos por obra (não misture correções de livros diferentes em um único commit).
  4. Abra o Pull Request apontando para `main`.
