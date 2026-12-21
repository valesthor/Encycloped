<div align="center">

# Encycloped

**Quadro infinito interativo, estático e local-first para estudo, ensino, mapas mentais e apresentações.**

Funciona 100% no navegador com **IndexedDB**, sem backend, sem login e pronto para **GitHub Pages**.

</div>

---

## Sumário

* [Sobre o Projeto](#sobre-o-projeto)
* [Principais Recursos](#principais-recursos)
* [Guia Rápido de Uso](#guia-r%C3%A1pido-de-uso)
* [Catálogo de Ferramentas e Objetos](#cat%C3%A1logo-de-ferramentas-e-objetos)
* [Personalização e Estilos](#personaliza%C3%A7%C3%A3o-e-estilos)
* [Menu de Contexto Inteligente](#menu-de-contexto-inteligente)
* [Menu Lateral (Hambúrguer)](#menu-lateral-hamb%C3%BArguer)
* [Atalhos de Teclado e Gestos](#atalhos-de-teclado-e-gestos)
* [Perguntas Frequentes (FAQ)](#perguntas-frequentes-faq)
* [Arquitetura e Dados Locais (IndexedDB)](#arquitetura-e-dados-locais-indexeddb)
* [Limitações Técnicas e Solução de Problemas](#limita%C3%A7%C3%B5es-t%C3%A9cnicas-e-solu%C3%A7%C3%A3o-de-problemas)
* [Vibe Coding e Créditos](#vibe-coding-e-cr%C3%A9ditos)
* [Licença](#licen%C3%A7a)

---

## Sobre o Projeto

O **Encycloped** nasceu inspirado em quadros livres como o Excalidraw, mas focado em **organizar conhecimento**, **montar aulas** e **criar apresentações interativas** em qualquer dispositivo (computador, tablet ou celular).

Em vez de depender de servidores ou contas, tudo fica salvo localmente no próprio navegador do usuário por meio de **IndexedDB** — e pode ser exportado/importado em arquivo quando você quiser fazer backup ou compartilhar um quadro.

> **Filosofia:** interface limpa, rótulos curtos (uma palavra com dicas em tooltip), controles padronizados no próprio design system, temas claro/escuro com alto contraste e modo de visualização que oculta toda a interface para apresentações.

---

## Principais Recursos

* **Quadro infinito responsivo:** pan, zoom com qualidade nítida (sem pixelização por cache de textura), pinça no toque e grade pontilhada alternável.
* **Mapas mentais com ramificações reais:** linhas e setas magnéticas se conectam às âncoras dos objetos, acompanham o movimento e permitem recolher/expandir nós aninhados em vários níveis.
* **Exclusão em cascata segura:** ao apagar um nó que possui filhos, você escolhe entre remover apenas aquele objeto ou toda a ramificação ligada a ele.
* **Guias magnéticas e cotas em pixels:** durante o arraste, linhas de alinhamento e indicadores de distância em `px` aparecem nas quatro faces (topo, baixo, esquerda e direita) em relação aos vizinhos.
* **Seleção translúcida:** arrastar no quadro cria uma área tracejada transparente para você enxergar exatamente o que está selecionando nos temas claro e escuro.
* **Sem sobreposição ao criar:** ramificações e duplicações são deslocadas automaticamente para áreas livres, preservando conexões internas quando um conjunto com linhas é duplicado.
* **Modo de visualização limpo:** oculta toda a barra superior, inspetor e menus, deixando apenas o botão de olho para sair.
* **Documentação integrada:** a página **Documentação** dentro do app lê diretamente o arquivo `./README.md` na raiz do repositório.
* **Exportação e importação:** salve backups completos dos seus quadros em JSON e restaure quando precisar.
* **Zero diálogos nativos:** alertas, confirmações e formulários usam componentes próprios no design system do Encycloped.

---

## Guia Rápido de Uso

1. **Abra o `index.html`** (ou acesse o link publicado no GitHub Pages). O projeto inicia com um quadro em branco (`Meu Quadro`), pronto para uso.
2. **Crie um objeto** usando a barra flutuante no topo (por exemplo, **Texto**, **Retângulo** ou **Tópico** em **Outros**).
3. **Edite o conteúdo:**
   * Clique duplo (ou toque duplo no celular) em **Texto**, **Retângulo** ou **Círculo** para editar diretamente no quadro.
   * Clique duplo nos demais objetos (**Tópico**, **Código**, **Citação**, **Caixa**, **Lista**, **FAQ**, **Quiz**, **Dica**, **Imagem**) para abrir o editor dedicado.
4. **Conecte ideias:** use a ferramenta **Linha** e arraste as pontas até as bolinhas magnéticas de um objeto, ou clique com o botão direito em qualquer objeto → **Ramificar**.
5. **Organize e alinhe:** arraste livremente usando as guias magnéticas e as cotas em pixels, ou selecione vários objetos para usar **Alinhar**, **Distribuir** e **Agrupar**.
6. **Personalize:** com um ou mais objetos selecionados, use o painel de estilos para ajustar cores, fonte (incluindo **Comic Shanns**), opacidade, bordas, cantos, setas e alinhamento.
7. **Apresente:** clique no ícone de **olho** para entrar no modo de visualização sem distrações.

---

## Catálogo de Ferramentas e Objetos

A barra flutuante agrupa as ferramentas para manter a tela limpa e sempre exibe o ícone da ferramenta ativa dentro do respectivo menu:

| Grupo | Ferramenta | Atalho | Função |
| :--- | :--- | :---: | :--- |
| **Ações** | Selecionar | `V` | Seleciona, move, redimensiona, gira e edita objetos |
| **Ações** | Mover | `H` | Arrasta livremente o quadro (ou segure `Espaço`) |
| **Standalone** | Texto | `T` | Caixa de texto com edição inline |
| **Formas** | Retângulo | `R` | Quadrado redimensionável livremente em retângulo |
| **Formas** | Círculo | `O` | Círculo redimensionável livremente em elipse |
| **Formas** | Linha | `L` | Linha conectável, conversível em seta de 1 ou 2 pontas (`Afiada`, `Curva`, `Dobrada`) |
| **Outros** | Tópico | — | Botão de mapa mental (abre modal ou expande/recolhe ramificações) |
| **Outros** | Código | — | Janela escura com destaque de sintaxe e cópia com 1 clique |
| **Outros** | Citação | — | Bloco editorial com barra lateral, texto e autor/fonte |
| **Outros** | Caixa | — | Caixa de seleção individual |
| **Outros** | Lista | — | Lista ordenada ou não, com opção de caixas de seleção internas |
| **Outros** | FAQ | — | Acordeão interativo de perguntas e respostas |
| **Outros** | Quiz | — | Avaliação com escolha única ou múltipla, destaque visual e correção |
| **Outros** | Dica | — | Balão informativo flutuante acionado por clique ou hover |
| **Mídia** | Link | — | Cartão clicável que abre o destino em nova aba |
| **Mídia** | Vídeo | — | Embed limpo sem barra de título (YouTube, Shorts, Vimeo ou MP4) |
| **Mídia** | Áudio | — | Enviar arquivo (IndexedDB) ou link de MP3/OGG/WAV, Spotify, YouTube ou SoundCloud |
| **Mídia** | Imagem | — | Enviar arquivo (IndexedDB) ou URL, com recorte integrado |
| **Mídia** | Arquivo | — | PDF, Word, Excel, SVG etc.; clique em qualquer ponto do card para abrir/baixar |
| **Standalone** | iFrame | — | Aceita tanto uma URL simples quanto a tag completa `<iframe src="...">` |

<details> <summary><strong>Como funcionam os objetos interativos em detalhes</strong></summary>

* **Tópico:** pode ser configurado para **Ramificar** (alterna visibilidade de todos os nós descendentes conectados por linhas, mesmo quando existem sub-ramificações já recolhidas) ou abrir um **Modal** com texto estendido.
* **Código:** oferece destaque de sintaxe automático para HTML/XML/SVG, CSS, JavaScript, Python, SQL, JSON e comandos de terminal (Bash/Shell), colorindo tags, atributos, IDs, strings, palavras-chave, comentários, números, funções e flags. O botão **Copiar** copia o conteúdo com um clique.
* **Quiz:** permite múltiplas perguntas, seleção única ou múltipla, destaque imediato da alternativa marcada antes da correção, botão **Verificar** com placar e botão **Refazer**.
* **Dica:** funciona tanto no modo de edição quanto no modo de visualização. No modo **Clique**, um clique rápido abre/fecha o balão sem conflitar com o arraste; no modo **Hover**, basta passar o mouse.
* **Comentários:** qualquer objeto pode receber comentários. No desktop, passar o mouse sobre o selo numérico exibe o balão; no celular/tablet, toque uma vez para visualizar e toque novamente (ou clique no balão) para editar.
* **iFrame seguro:** ao colar um código `<iframe ...>` completo, o Encycloped extrai apenas os atributos seguros (`src`, `title`, `width`, `height`) — nunca injeta HTML bruto na página.

</details>

---

## Personalização e Estilos

O painel de estilos atualiza o DOM diretamente, evitando perda de foco enquanto você escolhe cores, digita ou move sliders.

| Categoria | Opções disponíveis |
| :--- | :--- |
| **Texto** | Cor do texto, cor de fundo, tamanho da fonte, fonte (`Sans`, `Serif`, `Mono`, **Comic Shanns**), caixa alta/baixa, negrito, itálico, sublinhado, tachado, monoespaçado, alinhamento horizontal (`esquerda`, `centro`, `direita`, `justificado`) e vertical (`topo`, `meio`, `baixo`), opacidade |
| **Formas** | Fundo, contorno, espessura do traço, estilo do traço (`sólido`, `tracejado`, `pontilhado`), arredondamento de cantos e opacidade |
| **Linhas / Setas** | Cor, espessura, estilo do traço, ponta inicial e/ou final, tipo de seta (**Afiada**, **Curva** ou **Dobrada**) |
| **Mídia / iFrame** | Fundo do contêiner, contorno, espessura, arredondamento de cantos e opacidade |

> **Temas claro e escuro:** os objetos usam tokens semânticos (`auto`, `auto-soft`, `auto-primary`, `auto-success`, `auto-warning`) para se adaptarem automaticamente ao alternar o tema, mantendo contraste legível.

---

## Menu de Contexto Inteligente

O menu de botão direito (ou toque longo em mobile/tablet) muda conforme **onde** e **em quê** você clica:

* **No quadro vazio:** exibe apenas ações globais — `Colar`, `Selecionar tudo`, `Zoom` (`Aumentar`, `Diminuir`, `Ajustar`), `Ajustes` (`Grade`, `Encaixar`, `Centros`, `Tema`, `Visualizar`), `Desfazer`, `Refazer` e `Limpar`.
* **Em objetos selecionados:** exibe apenas ações pertinentes ao tipo — por exemplo:
  * `Editar` / `Editar texto` / `Editar seta` / `Recortar` (imagem)
  * `Expandir` / `Recolher` (tópico) e `Ramificar`
  * `Abrir` e `Traduzir` (para links e iFrames, abrindo via Google Tradutor em nova aba)
  * `Marcar`/`Desmarcar`, `Link`, `Comentar`
  * `Copiar`, `Duplicar`, `Estilos` (copiar/colar estilo), `Copiar link`
  * `Camadas`, `Alinhar`/`Distribuir` (com 2+/3+ objetos), `Agrupar`/`Desagrupar`, `Inverter`, `Enquadrar`, `Bloquear`, `Apagar`

---

## Menu Lateral (Hambúrguer)

* **Quadros:** crie, renomeie, abra ou exclua seus quadros salvos localmente.
* **Marcadores:** liste e navegue rapidamente para objetos marcados como favoritos.
* **Importar:** restaure quadros a partir de um arquivo `.json` exportado anteriormente.
* **Exportar:** baixe o quadro atual em formato `.json`.
* **Documentação:** abre a página completa de documentação consumindo `./README.md` na raiz do projeto.

---

## Atalhos de Teclado e Gestos

| Atalho / Gesto | Ação |
| :--- | :--- |
| `V` / `H` / `T` | Selecionar / Mover / Texto |
| `R` / `O` / `L` | Retângulo / Círculo / Linha |
| `Espaço` + arrastar | Mover o quadro temporariamente |
| `Scroll` / Pinça | Zoom centrado no cursor ou nos dedos |
| `Shift` + clique | Adicionar ou remover objeto da seleção |
| `Duplo clique` / `Duplo toque` | Editar conteúdo do objeto |
| `Toque longo` (mobile) | Abrir menu de contexto |
| `Ctrl/Cmd + Z` | Desfazer |
| `Ctrl/Cmd + Y` ou `Ctrl/Cmd + Shift + Z` | Refazer |
| `Ctrl/Cmd + A` | Selecionar tudo |
| `Ctrl/Cmd + C` / `Ctrl/Cmd + V` | Copiar / Colar |
| `Ctrl/Cmd + D` | Duplicar (com deslocamento sem sobreposição) |
| `Delete` / `Backspace` | Apagar seleção (pergunta se deseja apagar filhos) |
| `Esc` | Fechar menus/modais e limpar seleção |

---

## Perguntas Frequentes (FAQ)

<details> <summary><strong>Meus dados vão para algum servidor?</strong></summary>

Não. Todo o conteúdo dos quadros, preferências e arquivos enviados ficam armazenados apenas no **IndexedDB** do seu navegador. Se você limpar os dados do site ou trocar de dispositivo, exporte antes o quadro em JSON para fazer backup. </details>

<details> <summary><strong>Como o Encycloped carrega a documentação interna?</strong></summary>

Ao clicar em **Documentação** no menu lateral, a aplicação lê diretamente `./README.md` na raiz do projeto. Mantendo o arquivo `README.md` junto ao `index.html` no GitHub Pages, a documentação fica acessível diretamente dentro do app. </details>

<details> <summary><strong>Todos os links externos abrem em nova aba?</strong></summary>

Sim. Links, cartões de arquivo, ações de abrir iFrame e tradução usam `target="_blank" rel="noopener noreferrer"`. </details>

<details> <summary><strong>Por que não é possível traduzir automaticamente o texto dentro de um iFrame externo?</strong></summary>

Por segurança dos navegadores (*Same-Origin Policy*), uma página não tem permissão para ler ou modificar o DOM de um iframe hospedado em outro domínio. Para facilitar, o menu de contexto oferece a opção **Traduzir**, que abre a página diretamente no Google Tradutor em nova aba. </details>

---

## Arquitetura e Dados Locais (IndexedDB)

O projeto é uma aplicação web estática de arquivo único (`index.html`), com poucas dependências externas:

* **Ícones:** [Lucide](https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js)
* **Fonte opcional:** [Comic Mono / Comic Shanns](https://cdn.jsdelivr.net/npm/comic-mono@0.0.1/index.css) (com fallback para fontes do sistema)
* **Favicon:** embutido em base64 no próprio `<head>`

### Estrutura do IndexedDB (`encycloped_db`, v1)

| Object Store | Chave | Conteúdo |
| :--- | :--- | :--- |
| `boards` | `id` | Metadados do quadro (`title`, `viewport`, `settings`, `objects`, timestamps) |
| `assets` | `id` | Blobs de arquivos enviados localmente (imagens, áudios e documentos) |
| `preferences` | `key` | Preferências da interface (como tema e último quadro aberto) |

### Estrutura recomendada do repositório

```text
Encycloped/
├── index.html      # Aplicação principal (renomeie encycloped.html para index.html)
├── README.md       # Documentação no GitHub e na página interna do app
└── LICENSE         # Licença MIT
```

---

## Limitações Técnicas e Solução de Problemas

* **Avisos de `ERR_BLOCKED_BY_CLIENT` no console ao embutir YouTube:** são requisições internas de anúncios/telemetria do player bloqueadas por extensões de privacidade ou bloqueadores de anúncio. Não representam erro no Encycloped.
* **Avisos de `Tracking Prevention blocked access to storage`:** proteção de privacidade do navegador (como Microsoft Edge) restringindo cookies de terceiros dentro de iframes externos. O projeto já usa `youtube-nocookie.com/embed/...` para minimizar esses avisos.
* **Erro 153 no YouTube:** alguns ambientes de preview restritos removem o cabeçalho `Referer` exigido pelo YouTube. Quando publicado no GitHub Pages (com `referrerpolicy="strict-origin-when-cross-origin"`), o player funciona normalmente.
* **Quadro antigo salvo no navegador:** se testar versões anteriores e quiser zerar tudo, clique com o botão direito no quadro vazio → **Limpar**, ou exclua os quadros antigos em **Quadros**.

---

## Vibe Coding e Créditos

Este projeto foi idealizado, iterado e construído por meio de **vibe coding** em colaboração entre:

* **[@valesthor](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fvalesthor)** — concepção do produto, direção de UX, testes práticos, curadoria de recursos e decisões de design.
* **Gemini** — apoio na arquitetura, escrita, refatoração, depuração e documentação técnica.

---

## Licença

Distribuído sob a **Licença MIT**. Consulte o arquivo [LICENSE](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2Fvalesthor%2FEncycloped%2Fblob%2Fmain%2FLICENSE) para o texto completo.

```text
MIT License — Copyright (c) 2026 @valesthor
```