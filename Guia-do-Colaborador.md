# 🤝 Guia do Colaborador

O acervo do **OpenSciMD** é construído comunitariamente por leitores, tradutores, acadêmicos e revisores voluntários. Este guia orienta você passo a passo sobre como participar.

---

## 📂 Visão Rápida dos Diretórios

```text
openscimd/
├── content/
│   ├── articles/      # Artigos científicos publicados e validados
│   └── books/         # Livros e tratados clássicos finalizados
├── data/
│   ├── raw/           # PDFs originais brutos aguardando processamento
│   ├── draft/         # Rascunhos Markdown gerados via SalopDoc
│   └── review/        # Obras em estágio de revisão colaborativa
└── assets/
    ├── covers/        # Capas oficiais (mobile/, tablet/, desktop/)
    └── sources/       # Documentos-fonte originais preservados
```

---

## 📥 Como Inserir Novo Conteúdo

Existem duas rotas principais para incluir obras no acervo:

### 🔹 Rota A: Conversão Automática via PDF (SalopDoc)

Recomendado para artigos acadêmicos ou livros digitalizados em PDF:

1. **Adicione o PDF:** Salve o arquivo em `data/raw/` (ex: `data/raw/meu-artigo.pdf`).
2. **Execute o Conversor:**
   ```bash
   uv run openscimd import-pdf data/raw/meu-artigo.pdf -o data/draft/meu-artigo.md
   ```
   > [!TIP]
   > Para processar múltiplos PDFs de uma só vez, basta rodar `uv run openscimd batch-import`.

3. **Verificação Preliminar:** O SalopDoc gerará o arquivo com Frontmatter básico, remoção automática de quebras de linha/hifenização de fim de linha e notas de rodapé normalizadas.
4. **Mova para Revisão:** Transfira o arquivo para `data/review/` e inicie o saneamento editorial e ortográfico.

---

### 🔹 Rota B: Redação Direta em Markdown

Ideal para traduções digitadas ou transcrições diretas de edições antigas:

1. **Localização e Nomenclatura:** Crie o arquivo utilizando sempre letras minúsculas e hífens:
   - Artigos: `content/articles/<periodico>/<volume>/<slug-do-artigo>.md`
   - Livros: `content/books/<autor>/<slug-da-obra>.md`
2. **Cabeçalho Obrigatório:** Preencha o Frontmatter YAML no topo do documento seguindo as [Diretrizes de Metadados](Diretrizes-de-Metadados).
3. **Validação:** Execute a validação formal da estrutura:
   ```bash
   uv run openscimd validate
   ```

---

## ✏️ Como Sugerir Correções em Obras do Acervo

Se você notou erros tipográficos, falhas de OCR ou divergências com o texto original:

### Opção 1: Via Formulário no Navegador (Sem Git)
1. Acesse o formulário oficial: [Issue de Revisão Textual](https://github.com/HelenoSalgado/openscimd/issues/new?template=revisao_textual.yml).
2. Informe o **título da obra** e cole o **parágrafo completo com o erro**.

> [!NOTE]
> Citar o parágrafo completo é indispensável para que as ferramentas automatizadas de busca (`grep`) localizem instantaneamente a linha exata no repositório.

### Opção 2: Via Pull Request (Desenvolvedores e Editores)
1. Crie um branch limpo:
   ```bash
   git checkout -b fix/correcao-capitulo-o-peregrino
   ```
2. Realize o ajuste editorial no arquivo `.md`.
3. Valide localmente:
   ```bash
   uv run openscimd validate
   ```
4. Envie o commit e abra o Pull Request:

> [!IMPORTANT]
> **Commits Atômicos por Obra:**  
> Ao editar um livro ou artigo, faça o commit exclusivo para aquela obra. Evite misturar edições de obras diferentes em um mesmo commit, pois isso preserva o histórico de auditoria e garante que os leitores do aplicativo LeiaME saibam exatamente o que foi atualizado.
