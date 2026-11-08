# ✍️ Padrão Editorial e Aparato Crítico

Para assegurar a integridade filológica das obras clássicas e evitar colisões de notas entre o autor original, o tradutor e a comissão editorial, adota-se um padrão estrito de formatação no Markdown.

---

## 1. Separação de Notas de Rodapé por Prefixo

No texto em Markdown, utilize âncoras distintas dependendo de quem é o responsável pela anotação:

| Tipo de Nota | Formato da Âncora | Exemplo no Texto | Finalidade |
| :--- | :--- | :--- | :--- |
| **Nota do Autor Original** | Numérico puro (`[^1]`, `[^2]`) | `...na Metafísica[^3].` | Preserva correspondência 1:1 com a edição de referência e citações internacionais. |
| **Nota do Tradutor** | `[^nt1]`, `[^nt2]`, ... | `...o logos (λόγος)[^nt1].` | Esclarecimentos de termos da língua de partida, opções de tradução e filologia. |
| **Nota Editorial** | `[^ne1]`, `[^ne2]`, ... | `## Cap. 1[^ne1]` | Contexto histórico, paginação canônica crítica (ex: Bekker, Stephanus, CAG) ou dados da edição. |

---

## 2. Estrutura Canônica do Pós-Texto

As definições das notas devem ser agrupadas ao final do documento, após um único divisor horizontal `---`:

```markdown
---

### Notas Editoriais

[^ne1]: **Paginação Canônica**: As indicações marginais referem-se à edição crítica de Bekker (1831).

### Notas do Tradutor

[^nt1]: O termo grego *kinesis* foi traduzido como "movimento" no sentido estrito de mudança de estado.

### Notas de Rodapé

[^1]: Aristóteles, *Física*, II, 1, 192b 21-23.
[^2]: Simplício, *In Phys.*, p. 261, Diels.
```

---

## 3. Diretrizes Tipográficas

* **Aspas:** Use aspas tipográficas curvas (`“` e `”`) no texto em português. O comando `uv run openscimd clean-md` pode converter aspas retas automaticamente.
* **Travessões:** Para orações intercaladas ou diálogos, utilize travessão real (`—`) com espaço fino ou normal, evitando o uso de hifens duplos (`--`).
* **Itálicos:** Títulos de livros, obras de arte e palavras em línguas estrangeiras não aportuguesadas devem sempre ser formatados em itálico (ex: *De Trinitate*, *a priori*).
