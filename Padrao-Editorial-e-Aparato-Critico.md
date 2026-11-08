# ✍️ Padrão Editorial e Aparato Crítico

Em edições críticas e traduções de textos clássicos ou acadêmicos, é frequente a coexistência de notas do autor original, notas do tradutor e anotações editoriais. 

Para assegurar **fidelidade filológica 1:1** com os originais e evitar colisões, o **OpenSciMD** adota convenções formais de prefixos de âncora.

---

## 1. Convenção de Prefixos de Rodapé

| Tipo de Nota | Prefixo da Âncora | Exemplo no Texto | Função / Finalidade |
| :--- | :--- | :--- | :--- |
| **Nota do Autor Original** | Numérico puro (`[^1]`, `[^2]`) | `...na Metafísica[^3].` | Preserva correspondência direta com a numeração do PDF original e citações internacionais. |
| **Nota do Tradutor** | `[^nt1]`, `[^nt2]`, ... | `...o logos (λόγος)[^nt1].` | Esclarecimento de vocábulos na língua de partida, opções de tradução e etimologia. |
| **Nota Editorial** | `[^ne1]`, `[^ne2]`, ... | `## Cap. 1[^ne1]` | Paginação canônica (ex: Bekker, Stephanus, CAG), dados da edição ou notas da comissão. |

> [!WARNING]
> Nunca renumere as notas originais do autor para encaixar notas do tradutor no meio do texto. A integridade filológica exige que a nota `[^14]` do artigo corresponda rigorosamente à nota 14 da edição-fonte.

---

## 2. Estrutura Canônica do Pós-Texto

As declarações das notas devem ser posicionadas após um único divisor horizontal `---` ao final do texto, subdivididas em cabeçalhos de nível `###`:

```markdown
O método sugerido por Aristóteles na *Física*[^1] apoia-se em axiomas comuns (ἀξιώματα)[^nt1].

---

### Notas Editoriais

[^ne1]: **Paginação Canônica**: As indicações marginais referem-se à edição crítica de Bekker (1831).

### Notas do Tradutor

[^nt1]: O vocábulo grego *kinesis* foi vertido por "movimento" no sentido estrito de mudança qualitativa ou quantitativa.

### Notas de Rodapé

[^1]: Aristóteles, *Física*, II, 1, 192b 21-23.
```

---

## 3. Diretrizes Tipográficas

* **Aspas Curvas:** Sempre utilize aspas tipográficas (`“` e `”`), nunca aspas retas (`"`). Execute `uv run openscimd clean-md` para converter automaticamente.
* **Travessões:** Empregue o caractere de travessão real (`—`), evitando o uso de hifens duplos (`--`).
* **Itálicos:** Palavras em línguas estrangeiras não vernaculizadas e títulos de tratados devem estar em itálico (ex: *De Anima*, *in loco*, *ad hoc*).
