# 🏷️ Diretrizes de Metadados (MDC)

Todos os artigos em `content/articles/` e livros em `content/books/` iniciam com um cabeçalho YAML delimitado por `---`. Esses metadados alimentam o motor de busca do leitor **LeiaME**, os índices compilados e a catalogação científica.

---

## 📋 Exemplo Canônico de Artigo

```yaml
---
title: "Título Completo do Artigo Acadêmico"
journal: "Nome da Revista Científica"
volume: 1
issue: 2
pages: "101-112"
e_issn: "2790-0037"
DOI: "10.5281/zenodo.1234567"
date: "2026-06-18"
language: "pt-BR"
license: "CC BY 4.0"
udc: "004"

authors:
  - name: "Nome do Primeiro Autor"
    orcid: "0009-0005-0000-0000"
    email: "autor1@universidade.edu"
    affiliation: "Universidade Estadual"
  - name: "Nome do Segundo Autor"

summary: "Breve resumo do artigo (1 a 2 parágrafos) apresentando objetivo, método e conclusão."

categories:
  - "Computação"
  - "Filosofia"

keywords:
  - "Grandes Modelos de Linguagem"
  - "Lógica Matemática"
---
```

---

## 📚 Exemplo Canônico de Livro

```yaml
---
title: "O Peregrino"
author: "John Bunyan"
translator: "Nome do Tradutor da Edição"
date: "1678"
language: "pt-BR"
license: "Domínio Público"
isbn: "978-0000000000"

summary: "Tratado clássico alegórico da jornada cristã da Cidade da Destruição até a Cidade Celestial."

categories:
  - "Literatura"
  - "Teologia"
---
```

---

## 🎯 O Princípio da Separação Semântica

Para manter a taxonomia limpa, simples e sem redundâncias:

### 1. `categories` (Disciplinas Canônicas Gerais)
* Contém **apenas grandes disciplinas e áreas do conhecimento**.
* Sempre **substantivos simples** (ex: `Filosofia`, e não `Filosofia Medieval`; `História`, e não `História da Igreja`).
* A lista deve estar sempre em **ordem alfabética**.
* Disciplinas pré-aprovadas aceitas pelo validador:
  - *Administração, Antropologia, Arquitetura, Arqueologia, Artes, Astronomia, Biologia, Ciência Política, Computação, Comunicação, Direito, Economia, Educação, Engenharia, Filosofia, Física, Geografia, Geologia, História, Letras, Linguística, Literatura, Matemática, Medicina, Música, Psicologia, Química, Saúde Pública, Sociologia, Teologia*.

### 2. `keywords` (Termos Específicos & Escolas de Pensamento)
* Utilizada **exclusivamente em artigos científicos** (livros **não** utilizam `keywords`).
* Absorve recortes cronológicos, autores estudados, métodos e correntes conceituais (ex: `Patrística`, `Reforma Protestante`, `Petrus Ramus`, `Redes Neurais`).
