# 🏷️ Diretrizes de Metadados (MDC)

Todos os arquivos em `content/articles/` e `content/books/` iniciam com um cabeçalho YAML delimitado por `---`. Esses metadados alimentam os mecanismos de busca do leitor **LeiaME**, a API pública e a indexação geral do repositório.

---

## 📋 Modelo de Metadados: Artigo Científico

```yaml
---
title: "Induções Estruturais para Alucinações em Modelos de Linguagem"
journal: "Revista Brasileira de Computação"
volume: 12
issue: 3
pages: "45-62"
e_issn: "2316-9907"
DOI: "10.5281/zenodo.1234567"
date: "2026-04-15"
language: "pt-BR"
license: "CC BY 4.0"
udc: "004.8"

authors:
  - name: "Heleno Salgado"
    orcid: "0009-0005-0000-0000"
    email: "contato@exemplo.org"
    affiliation: "Universidade Estadual"
  - name: "Autor Colaborador"

summary: "Estudo analítico sobre as causas formais de indução em loops de correção de LLMs e mitigação via RAG determinístico."

categories:
  - "Computação"
  - "Filosofia"

keywords:
  - "Modelos de Linguagem"
  - "Lógica Matemática"
---
```

---

## 📚 Modelo de Metadados: Livro Clássico

```yaml
---
title: "O Peregrino"
author: "John Bunyan"
translator: "Eduardo Moreira"
date: "1678"
language: "pt-BR"
license: "Domínio Público"
isbn: "978-0000000000"

summary: "Tratado alegórico clássico sobre a jornada do cristão desde a Cidade da Destruição até a Cidade Celestial."

categories:
  - "Literatura"
  - "Teologia"
---
```

---

## 🎯 O Princípio da Separação Semântica

Para evitar redundâncias e manter o catálogo preciso e ordenado:

> [!IMPORTANT]
> ### 1. `categories` (Grandes Áreas do Conhecimento)
> * Contém **somente grandes disciplinas acadêmicas formais**.
> * Sempre substantivos simples no singular/plural padrão (ex: use `Filosofia`, e **não** `Filosofia Antiga`; use `História`, e **não** `História da Igreja`).
> * A lista deve estar **sempre em ordem alfabética**.
> * **Disciplinas autorizadas pelo validador:**  
>   *Administração, Antropologia, Arqueologia, Arquitetura, Artes, Astronomia, Biologia, Ciência Política, Computação, Comunicação, Direito, Economia, Educação, Engenharia, Filosofia, Física, Geografia, Geologia, História, Letras, Linguística, Literatura, Matemática, Medicina, Música, Psicologia, Química, Saúde Pública, Sociologia, Teologia*.

---

> [!NOTE]
> ### 2. `keywords` (Termos Específicos & Escolas de Pensamento)
> * Utilizada **exclusivamente em artigos científicos**.
> * **Proibição em Livros:** Obras em `content/books/` **não utilizam a chave `keywords`**.
> * Absorve períodos históricos, autores específicos, metodologias e correntes (ex: `Patrística`, `Petrus Ramus`, `Processo de Sócrates`, `Modelos de Linguagem`).
