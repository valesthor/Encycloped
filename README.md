<div align="center">

# Encycloped

**Quadro infinito interativo, estático e local-first para estudo, mapas mentais e apresentações.**

100% no navegador com **IndexedDB**, sem backend, sem login e pronto para **GitHub Pages**.

</div>

---

## Visão Geral

O **Encycloped** reúne a liberdade de um quadro infinito com blocos ricos para organizar conhecimento e montar aulas em desktop, tablet ou celular. Todo o conteúdo é salvo localmente no **IndexedDB** e pode ser exportado ou restaurado em `.encycloped.json`.

* **Interface limpa:** rótulos curtos, tooltips contextuais, controles padronizados e temas claro/escuro com cores semânticas (`auto`) e contraste automático para fundos personalizados.
* **Renderização incremental:** adicionar, editar, mover ou interagir com um objeto não recria o restante do quadro, evitando recarregar iframes, vídeos, áudios, imagens e Markdown.
* **Proteção contra cliques acidentais:** no modo edição, toda a área de mídias, links, iFrames e Markdown serve para selecionar e arrastar; links e badges de link exigem duplo clique para abrir (ou 1 clique no Modo Visualização).
* **Links internos vs. externos:** links externos abrem em nova aba (`target="_blank"`), enquanto âncoras internas (`#board=...&obj=...`, geradas por **Copiar link**) navegam até o objeto na mesma aba sem recarregar, expandindo tópicos pais recolhidos e destacando o destino.
* **Persistência confiável:** salvamento automático com debounce e `flush` imediato ao sair ou ocultar a aba (`beforeunload` / `visibilitychange`), além de diretivas `no-cache`.

---

## Ferramentas e Objetos

| Grupo | Ferramenta | Atalho | Descrição |
| :--- | :--- | :---: | :--- |
| **Ações** | Selecionar | `V` | Seleciona, move, redimensiona, gira e edita |
| **Ações** | Mover | `H` | Arrasta o quadro (ou segure `Espaço`) |
| **Standalone** | Texto | `T` | Texto inline com formatação granular e links por seleção |
| **Formas** | Retângulo | `R` | Retângulo livre com texto inline |
| **Formas** | Círculo | `O` | Círculo/elipse com texto inline |
| **Formas** | Linha | `L` | Conector magnético (`Afiada`, `Curva`, `Dobrada`), arrastável pelo corpo ou pontas |
| **Outros** | Tópico | — | Ramificação colapsável ou modal com **Conteúdo** e **Recursos** |
| **Outros** | Markdown | — | Visualizador isolado (GFM, tabelas, HTML/CSS seguro e âncoras) |
| **Outros** | Código | — | Destaque de sintaxe automático e cópia com 1 clique |
| **Outros** | Citação | — | Bloco editorial com autor/fonte e suporte a `[texto](url)` |
| **Outros** | Caixa | — | Checkbox individual |
| **Outros** | Lista | — | Ordenada/marcadores, com checkboxes e modal (**Conteúdo** + **Recursos**) por item |
| **Outros** | FAQ | — | Acordeão interativo com suporte a `[texto](url)` nas respostas |
| **Outros** | Quiz | — | Escolha única ou múltipla, correção e placar |
| **Outros** | Dica | — | Balão flutuante por clique ou hover |
| **Mídia** | Link | — | Cartão clicável (externo em nova aba; interno como âncora no quadro) |
| **Mídia** | Vídeo | — | YouTube, Shorts, Vimeo ou MP4 |
| **Mídia** | Áudio | — | Upload local (IndexedDB) ou MP3/OGG/WAV, Spotify, YouTube, SoundCloud |
| **Mídia** | Imagem | — | Upload local ou URL, com recorte integrado (`zoom`, `X`, `Y`) |
| **Mídia** | Arquivo | — | PDF, Office, SVG etc. |
| **Standalone** | iFrame | — | Aceita URL ou tag `<iframe>` (extrai apenas atributos seguros) |

### Destaques dos Objetos Interativos

* **Markdown nativo e isolado:** cada objeto armazena seu próprio conteúdo em `IndexedDB` (sem compartilhar estado entre cards). Usa `marked@12.0.2` (GFM, tabelas com rolagem horizontal, HTML/CSS inline seguro) e bloqueia execução de `<script>` e handlers `on*`.
  * **Ancoragem interna:** links `#secao` (incluindo acentos, pontuação e `<a name="...">`) rolam suavemente dentro do próprio card sem alterar a URL do quadro.
  * **Scroll direto:** girar a roda do mouse sobre o card rola o conteúdo mesmo sem ativar o modo de interação (`Ctrl/Cmd + Scroll` dá zoom).
  * **Botão `Usar` / `Mover`:** aparece apenas no hover, seleção ou enquanto ativo, liberando rolagem touch e cliques em links sem perder a posição de rolagem ao sair.
* **Modais de Tópico e Lista:** separam visualmente **Conteúdo** e **Recursos** (botões de link externos ou âncoras internas). Em **Listas**, clicar no checkbox marca/desmarca sem abrir o modal; clicar no texto do item abre o modal. Tópicos configurados como **Modal** permanecem modais mesmo quando linhas são conectadas a eles.
* **Mapas mentais, grupos e exclusão segura:** linhas se prendem às 4 âncoras e acompanham o movimento (ou podem ser arrastadas pelo corpo). Cadeado de bloqueio aparece só no hover/seleção; bloquear/desbloquear e **Alinhar / Distribuir** tratam cada grupo como uma única unidade. Apagar um nó com filhos pergunta se deseja remover só o nó ou toda a ramificação.
* **Comentários:** qualquer objeto aceita comentários (hover no selo numérico no desktop; toque no mobile).
* **Modo Visualização:** oculta barras, inspetor e alças, mantendo apenas o botão de sair e liberando cliques diretos em links, mídias e Markdown.

---

## Personalização, Links Inline e Precisão

O inspetor lateral atualiza o DOM ao vivo sem perder foco:

* **Formatação e links granulares:** ao editar `Texto`, `Retângulo` ou `Círculo` e selecionar um trecho, **negrito**, **itálico**, **sublinhado**, **tachado**, **monoespaçado**, **fonte**, **tamanho**, **caixa**, **cor**, **fundo do texto** e **link** (`Ctrl/Cmd + K`) aplicam apenas à seleção (HTML sanitizado). Em **FAQ**, **Citação** e modais de **Tópico/Lista**, use `[texto](url)`.
* **Contraste automático:** objetos com fundo sólido personalizado ajustam a cor de texto `auto` por luminância (`#0f172a` ou `#f8fafc`), preservando a leitura ao alternar entre tema claro e escuro.
* **Guias magnéticas no arraste e redimensionamento:** alinhamento magnético a bordas e centros com cotas em `px` ao mover e linhas-guia em tempo real ao esticar qualquer face ou canto.
* **Estilos gerais:** fundo, contorno (cor, espessura, estilo), cantos, opacidade, alinhamento horizontal/vertical e fontes (`Sans`, `Serif`, `Mono` e **Comic Shanns**).

---

## Atalhos e Gestos

| Atalho / Gesto | Ação |
| :--- | :--- |
| `V` / `H` / `T` / `R` / `O` / `L` | Selecionar / Mover / Texto / Retângulo / Círculo / Linha |
| `Setas` / `Shift + Setas` | Mover seleção em `1px` / `10px` |
| `Espaço` + arrastar | Pan temporário do quadro |
| `Scroll` / Pinça | Zoom (ou rola o conteúdo quando sobre Markdown/listas/FAQ/quiz/código) |
| `Shift` + clique | Seleção múltipla |
| `Duplo clique` / `Duplo toque` | Editar objeto, abrir link/arquivo ou interagir com mídia/iFrame |
| `Botão direito` / `Toque longo` | Menu de contexto adaptativo (camadas, alinhar/distribuir grupos, agrupar, bloquear grupo, estilos, traduzir iFrame/link) |
| `Ctrl/Cmd + B / I / U` | Negrito / Itálico / Sublinhado (durante edição de texto) |
| `Ctrl/Cmd + K` | Inserir ou remover link na seleção de texto |
| `Ctrl/Cmd + Enter` | Aplicar conteúdo no editor Markdown |
| `Ctrl/Cmd + Z` / `Y` | Desfazer / Refazer |
| `Ctrl/Cmd + A / C / V / D` | Selecionar tudo / Copiar / Colar / Duplicar |
| `Delete` / `Backspace` | Apagar seleção |
| `Esc` | Fechar menus/modais, sair de `Usar` e limpar seleção |

### Experiência Mobile

Em telas `<= 820px`, a barra de ferramentas permanece no topo com rolagem horizontal e menus abrindo para baixo, as alças de redimensionamento têm área de toque ampliada e o Markdown ativo usa rolagem vertical nativa (`touch-action: pan-y`).

---

## Arquitetura e Dados

Aplicação estática de arquivo único (`index.html`) com:

* **Ícones:** [Lucide](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js)
* **Markdown:** [Marked 12.0.2](https://cdn.jsdelivr.net/npm/marked@12.0.2/marked.min.js)
* **Fonte opcional:** [Comic Mono / Comic Shanns](https://cdn.jsdelivr.net/npm/comic-mono@0.0.1/index.css)

| Object Store (`encycloped_db`, v1) | Chave | Conteúdo |
| :--- | :--- | :--- |
| `boards` | `id` | Título, `viewport`, `settings`, `objects` e timestamps |
| `assets` | `id` | Arquivos enviados localmente (imagens, áudios, documentos) |
| `preferences` | `key` | Tema e último quadro aberto |

```text
Encycloped/
├── index.html      # Aplicação completa
├── README.md       # Documentação no GitHub e dentro do app
└── LICENSE         # Licença MIT
```

> **Documentação interna:** o botão **Documentação** no menu lateral carrega diretamente `./README.md` na raiz do repositório.

---

## FAQ Rápida

<details> <summary><strong>Meus dados vão para algum servidor?</strong></summary>

Não. Tudo fica no **IndexedDB** do seu navegador. Use **Exportar** no menu lateral para gerar backups em `.encycloped.json`. </details>

<details> <summary><strong>Posso executar JavaScript dentro do objeto Markdown?</strong></summary>

Não. Por segurança, tags `<script>` e atributos de evento (`on*`) são removidos automaticamente na renderização. </details>

<details> <summary><strong>Avisos do YouTube no console ou Erro 153?</strong></summary>

`ERR_BLOCKED_BY_CLIENT` costuma vir de bloqueadores de anúncio; `Tracking Prevention` vem da restrição de cookies de terceiros (o app já usa `youtube-nocookie.com`). O Erro 153 ocorre apenas em previews restritos que removem o cabeçalho `Referer` — no GitHub Pages o player funciona normalmente. </details>

<details> <summary><strong>Por que não traduzir automaticamente um iFrame externo?</strong></summary>

Por segurança dos navegadores (*Same-Origin Policy*), não é possível alterar o DOM de outro domínio. O menu de contexto oferece **Traduzir**, abrindo a página no Google Tradutor em nova aba. </details>

---

## Créditos e Licença

Desenvolvido via **vibe coding** por **[@valesthor](https://github.com/valesthor)** com apoio do **Gemini**.

Distribuído sob a [Licença MIT](https://github.com/valesthor/Encycloped/blob/main/LICENSE) — Copyright (c) 2026 @valesthor.
