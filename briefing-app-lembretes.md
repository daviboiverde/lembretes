# Briefing — App de Lembretes Pessoais (estilo "Frequência da Faculdade")

Cola isso na outra conversa/pasta como prompt inicial.

====================================================
OBJETIVO
====================================================

Criar um app HTML único (single-file), pessoal, pra anotar e lembrar tarefas/coisas a fazer no dia a dia — sem backend, tudo salvo no navegador (localStorage). Mesma arquitetura e qualidade visual do app "Controle de Frequência" já existente, mas para outro propósito: lista de tarefas/lembretes, não frequência acadêmica.

====================================================
STACK / ARQUITETURA
====================================================

- Um único arquivo `index.html` (HTML + CSS + JS tudo junto, sem build step)
- Sem framework — JS puro (vanilla), manipulação direta de DOM via `innerHTML`
- GSAP via CDN (`cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js`) pra todas as animações
- localStorage pra persistir os dados (uma chave tipo `todo_app_v1`)
- PWA instalável: `manifest.json` + `sw.js` (service worker com estratégia network-first — não cache-first, pra sempre pegar versão nova quando online)
- Hospedagem: GitHub Pages (repo público, arquivo publicado como `index.html` na raiz)
- Favicon/ícones: gerar a partir de uma imagem/logo (favicon.ico, apple-touch-icon.png, icon-192.png, icon-512.png)

====================================================
ESTILO VISUAL (copiar exatamente)
====================================================

Tema dark "cinema mobile", paleta indigo:

```css
--bg:#050506;
--bg2:#0a0a0c;
--card:#0d0e12;
--card2:#15161d;
--line:rgba(255,255,255,.08);
--txt:#ededef;
--muted:#8a8f98;
--accent:#818cf8;
--accent2:#5e6ad2;
--accent-glow:rgba(94,106,210,.35);
--green:#22c55e;
--yellow:#f59e0b;
--red:#ef4444;
--blue:#3b82f6;
--radius:16px;
--ease:cubic-bezier(.16,1,.3,1);
```

- Fonte: Inter (Google Fonts)
- Cards com `border-radius:16px`, fundo `var(--card)`, borda sutil `var(--line)`, indicador de status lateral via `box-shadow: inset 3px 0 0 <cor>`
- Header sticky no topo com blur (`backdrop-filter:blur(20px)`)
- Tabbar fixa embaixo com indicador deslizante (pill) animado por GSAP acompanhando a aba ativa
- `viewport-fit=cover` + `env(safe-area-inset-*)` em elementos fixos (header, tabbar, toasts, modais) pra não cortar em iPhone com notch/home indicator
- Mobile-first, max-width 520px centralizado, sem scroll horizontal

====================================================
ANIMAÇÕES (GSAP, padrão a seguir)
====================================================

- Troca de aba: fade + translateY leve (`opacity:0→1, y:10→0, duration:.35, ease:"power2.out"`)
- Listas: stagger de entrada (`gsap.from(items, {opacity:0, y:14, stagger:.05, ease:"power2.out"})`)
- Botões/toggles: pop de escala ao selecionar (`scale:.92→1, ease:"back.out(3)"`)
- Modais: abrir com scale+fade (`scale:.85→1, ease:"back.out(1.7)"`), fechar mais rápido e linear
- Toast de feedback: entrada com bounce (`ease:"back.out(2)"`), pode ter botão de ação (ex: "Desfazer")
- Ações destrutivas (excluir item): anima saída (fade + collapse de altura) antes de remover do array, e some SEM usar `confirm()` nativo do navegador (usar modal próprio — `confirm()` não aparece de forma confiável em PWA instalado)

====================================================
ESTRUTURA DE ABAS (sugestão, adaptar livre)
====================================================

1. **Hoje** (aba padrão ao abrir) — tarefas do dia, pode marcar como concluída
2. **Todas** — lista completa, com filtro (pendentes/concluídas/todas) e busca por texto
3. **Categorias** (opcional) — agrupar por tag/categoria (ex: Casa, Trabalho, Pessoal)
4. **Estatísticas** (opcional) — quantas tarefas concluídas na semana, sequência de dias produtivos, etc.

====================================================
FUNCIONALIDADES BASE
====================================================

- Criar tarefa: texto, data/hora opcional, categoria opcional, prioridade opcional (baixa/média/alta com cor)
- Marcar como concluída (toggle, com animação de check)
- Editar tarefa existente
- Excluir com confirmação em modal próprio + toast "Desfazer" (guarda item removido por alguns segundos antes de descartar de vez)
- Ordenação automática: pendentes primeiro, concluídas por último (ou ocultas por padrão com toggle "mostrar concluídas")
- Contador/resumo no topo (ex: "3 de 8 concluídas hoje")

====================================================
BACKUP
====================================================

- Botão "Exportar backup" → gera `.json` com todas as tarefas, baixa como arquivo
- Botão "Importar backup" → input file escondido, lê `.json`, valida estrutura, pede confirmação (modal, ação destrutiva) antes de substituir os dados atuais

====================================================
NÃO PRECISA (a menos que queira)
====================================================

- Login/autenticação (uso pessoal, um dispositivo)
- Backend/API — tudo local
- Notificações push (complexo pra PWA no iOS, pode ficar de fora)

====================================================
ENTREGA
====================================================

Ao terminar, publicar em GitHub Pages (repo novo, arquivo como `index.html` na raiz) e me passar o link.
