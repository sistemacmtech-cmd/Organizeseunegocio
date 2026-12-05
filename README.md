# Organize Seu Negócio em 7 Dias — Carlamitertech (v2)

## O que mudou nesta versão

A versão anterior tinha 3 arquivos separados (`index.html`, `apostila.html` e
`estoque.html`). Se a Carla abria só o `index.html` sozinho, a apostila e o
controle de estoque não apareciam — e os vídeos podiam não carregar.

Nesta versão v2, **tudo está em UM único arquivo `index.html`**:
- as **7 aulas** completas (aula 1 a aula 7), cada uma com vídeo e roteiro completo
- a **apostila** completa, dentro do mesmo arquivo (seção "Apostila")
- o **controle de estoque** completo, dentro do mesmo arquivo (seção "Controle de Estoque")

Os vídeos, os ícones e os arquivos do PWA (`manifest.webmanifest` e `sw.js`)
continuam em pastas separadas, porque o navegador precisa deles como arquivos.

## Como hospedar no GitHub Pages — IMPORTANTE

**Suba a PASTA INTEIRA, não só o `index.html` sozinho.** Se subir só o
`index.html`, os vídeos não vão tocar e o app não vai instalar.

1. Crie um repositório no GitHub (nome sugerido: `organize-seu-negocio-7-dias`).
2. Suba **todos os arquivos e pastas** desta pasta `curso-organize-negocio-v2/`:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - pasta `icons/` (icon-192.png, icon-512.png, icon.svg)
   - pasta `videos/` (aula1.mp4 … aula7.mp4)
3. No GitHub, vá em **Settings > Pages > Deploy from a branch**, branch
   `main`, pasta `/ root`.
4. Espere alguns minutos e abra:
   `https://<seu-usuario>.github.io/organize-seu-negocio-7-dias/`

## Como abrir no computador

- Jeito simples: abra o arquivo `index.html` no navegador. As aulas, a
  apostila e o estoque funcionam. Os vídeos funcionam se a pasta `videos/`
  estiver junto.
- Para testar o PWA (instalar/offline), use um servidor local, porque o
  service worker só funciona por HTTPS ou localhost:
  `python3 -m http.server 8000` dentro desta pasta, depois abra
  `http://localhost:8000/`

## O que tem dentro

- **7 aulas:** clientes, agenda, dinheiro, estoque, preço, rotina e revisão
  com plano de 30 dias. Cada aula tem vídeo, roteiro completo fala por fala,
  tarefa do dia e checklist. Marque "Marcar aula como concluída" — o
  progresso fica salvo no navegador.
- **Apostila (brinde):** resumo das 7 aulas, checklists dos 7 dias, os 3
  números da semana, plano de 30 dias em 5 linhas, modelos de lista de
  clientes e de controle financeiro, frases prontas para o WhatsApp e rotina
  de manutenção (5 min/dia, 30 min/semana, 1 h/mês). O botão "Imprimir /
  Salvar apostila em PDF" imprime **só a apostila**.
- **Controle de estoque:** cadastrar produto, entrada e saída, alerta de
  estoque baixo, busca, exportar CSV, imprimir. Dados salvos no navegador
  (localStorage, chave `cm_curso_estoque`).

## Limitação honesta

Os 7 vídeos são resumos de **10 segundos** de cada aula, com narração calma
em off — não são as aulas completas de 8 a 15 minutos. O ensino completo está
no roteiro escrito em cada aula.
