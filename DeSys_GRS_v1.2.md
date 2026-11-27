# DeSys GRS — Design Systems General Rules & Standards

Fonte única de padrões visuais e de comportamento para IDP, TRILHA, CRMappy, CapitalAppy e todo novo projeto da família.
Versão 1.2 · 11/11/2026 · FL + Eva.

Esta versão reúne quatro fontes: o PDF "IDP — Design System CSS v1.0", a skill `cognosone-design-system` v1.0.2, as decisões aprovadas no CapitalAppy (menu lateral, tema, topo da página) e a renomeação do documento para DeSys GRS. Onde as fontes divergem, a seção 18 registra o que foi decidido.

**Sobre o nome.** Até a v1.1 este documento se chamava "DS IDP", porque nasceu do design system do produto IDP. A partir da v1.2 o documento passa a se chamar **DeSys GRS**, para deixar claro que ele é o padrão de todos os produtos da família (IDP, TRILHA, CRMappy, CapitalAppy e os futuros), e não um padrão específico do produto IDP.

O prefixo técnico usado no código (`idp-bg`, `idp-brand`, `idp-theme`, `idp-sidebar-mode` etc.) continua exatamente o mesmo — nada muda no código já publicado. Ele passa a significar **IDP — Identity & Design Product**: o conjunto de tokens e regras que garante consistência visual, de marca e de experiência do usuário em qualquer produto que o use. Em outras palavras: o documento é o DeSys GRS; o prefixo técnico que ele define é o IDP.

---

## 1. Regras de ouro

1. **A referência manda.** O que já existe e foi aprovado (idp_v01 em produção, CRMappy para menu lateral, abas e subabas) se copia como está. Ninguém inventa comportamento. Se a referência não cobre o caso, reporta-se e FL decide.
2. **Nunca hardcode.** Toda cor, tamanho, raio, espaçamento de componente e duração de transição vem de token. Nenhum `#hex`, `w-[...]` ou `h-[...]` dentro de `.tsx`.
3. **Pesos de fonte só 400 e 500.** Nunca 600 ou 700.
4. **Verde só para ação primária** e para o estado ativo. Nunca decorativo.
5. **Vermelho só para o destrutivo** (excluir, sair). Nunca para outro estado.
6. **O tema vale para a tela inteira**, inclusive o menu lateral. Todo componente novo usa só tokens, então herda o tema sozinho.
7. **Ações de linha só aparecem no hover da linha.**
8. **Toda tabela tem ordenação em todas as colunas e coluna STATUS.**
9. **Todo campo de texto longo é redimensionável na vertical.**
10. **Novos módulos herdam o padrão.** Não criam tokens próprios, só os que faltam e com o prefixo do componente (exemplo: `--sidebar-*`).
11. **O código real prevalece sobre a documentação.** Se o código aprovado e este documento divergirem, corrige-se o documento.

---

## 2. Stack

| Camada | Tecnologia | Observação |
|---|---|---|
| UI | React 18 | |
| Linguagem | TypeScript strict | |
| Estilo | Tailwind CSS v3 | Não usar v4. O arquivo de configuração pode ser `.js` ou `.ts`, conforme o projeto |
| Componentes | shadcn/ui sobre Radix UI | Base de Dialog, Sheet, AlertDialog, Select, Tabs, Tooltip |
| Ícones | lucide-react | Contorno, traço 1.5 (exceção: menu lateral, seção 9) |
| Formulários | react-hook-form + zod | |
| Toasts | sonner | Seção 13 |
| Animações | tailwindcss-animate | Framer Motion não é usado em projetos novos (a idp_v01 o usa só na tabela) |
| Utilitários | clsx + tailwind-merge | Função `cn()` em todo componente de UI |
| Roteamento | react-router-dom v7 | |
| Backend | Supabase PostgreSQL + RLS | DDL sempre por migração numerada |

Fonte: **Inter** (corpo) e DM Mono (código, quando necessário). Nunca DM Sans.

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:ital,opsz,wght@0,14..32,100..900;1,14..32,100..900&display=swap');
body { font-family: 'Inter', sans-serif; font-feature-settings: "cv02","cv03","cv04","cv11"; }
```

---

## 3. Tipografia

| Nível | Tamanho | Peso | Classe |
|---|---|---|---|
| KPI / display | 28px | 500 | `text-[28px] font-medium` (permitido só em KPI) |
| Título de Sheet e modal | 20px | 500 | `text-xl font-medium` |
| Título de página | 18px | 500 | `text-lg font-medium` |
| Corpo | 14px | 400 | `text-sm` |
| Célula de tabela | 13.5px | 400 | `text-idp-cell` |
| Label de campo e header de tabela | 10px, caixa alta, espaçamento 0.06em | 500 | `text-idp-header uppercase tracking-idp-header` |
| Badge | 11px, caixa alta, espaçamento 0.05em | 500 | `text-[11px] font-medium tracking-idp-badge` |
| Texto digitado em input | 14px | 400 | `text-idp-input` |

---

## 4. Tokens de cor

Ativação do tema: atributo `data-theme="dark"` no `<html>`. Claro é o padrão (sem atributo).

### 4.1 Tema claro

| Token | Valor | Uso |
|---|---|---|
| `--color-bg` | `#F5F4F1` | Fundo da página (off-white aquecido, nunca branco puro) |
| `--color-surface` | `#FFFFFF` | Cards, painéis, modais |
| `--color-border` | `#E8E6E1` | Bordas de cards e separadores |
| `--color-border-input` | `#E0DDD8` | Bordas de campos |
| `--color-text-primary` | `#2A2A2A` | Texto principal |
| `--color-text-muted` | `#999999` | Headers de tabela, placeholders, metadados |
| `--color-primary` | `#22C55E` | Botão principal, item ativo, barra de progresso, foco |
| `--color-primary-hover` | `#16A34A` | Hover do botão primário |
| `--color-danger` | `#EF4444` | Excluir, sair, erros críticos |
| `--color-danger-hover` | `#DC2626` | Hover do destrutivo |
| `--color-badge-green-bg` / `-text` | `#DCFCE7` / `#15803D` | Ativo, sucesso |
| `--color-badge-amber-bg` / `-text` | `#FEF3C7` / `#92400E` | Atenção |
| `--color-badge-red-bg` / `-text` | `#FEE2E2` / `#991B1B` | Inativo, erro |
| `--color-badge-blue-bg` / `-text` | `#DBEAFE` / `#1E40AF` | Informação |

### 4.2 Tema escuro

| Token | Valor |
|---|---|
| `--color-bg` | `#1A1A1A` |
| `--color-surface` | `#222222` |
| `--color-border` | `#2A2A2A` |
| `--color-border-input` | `#333333` |
| `--color-text-primary` | `#E5E5E5` (ver seção 18, item 1) |
| `--color-text-muted` | `#777777` |
| `--color-primary`, `--color-primary-hover`, `--color-danger`, `--color-danger-hover` | iguais ao claro |
| Badges verde / âmbar / vermelho / azul (fundo) | `rgba(34,197,94,0.15)` / `rgba(245,158,11,0.15)` / `rgba(239,68,68,0.15)` / `rgba(59,130,246,0.15)` |
| Badges (texto) | `#4ADE80` / `#FBBF24` / `#F87171` / `#60A5FA` |

Texto de badge no escuro precisa ser legível sobre o fundo translúcido (corrigido no CapitalAppy, Bloco 5).

### 4.3 Tema sépia (opcional)

Os três temas da skill 1.0.2 continuam disponíveis, mas o sépia só entra em projeto que o peça. Valores: bg `#F5F0E8`, surface `#FFFFFF`, border `#D4C4A8`, border-input `#C8B99A`, text-primary `#2A1F14`, text-muted `#8A7560`. Os valores de badge e os tokens de menu lateral no sépia ainda não foram validados visualmente (seção 18, item 5).

### 4.4 Outros tokens

| Token | Valor |
|---|---|
| `--font-size-table-header` | 10px |
| `--font-size-table-cell` | 13.5px |
| `--font-size-input` | 14px |
| `--letter-spacing-header` | 0.06em |
| `--letter-spacing-badge` | 0.05em |
| `--radius-card` | 6px |
| `--radius-input` | 4px |
| `--radius-badge` | 20px |
| `--radius-btn` | 4px |
| `--color-row-hover` | `#F9F8F5` no claro (hover de linha de tabela) |
| Transição padrão | 200ms ease-in-out |

### 4.5 Tokens Tailwind

| Classe | Variável |
|---|---|
| `idp-bg` | `--color-bg` |
| `idp-surface` | `--color-surface` |
| `idp-border` | `--color-border` |
| `idp-input` | `--color-border-input` |
| `idp-primary` | `--color-text-primary` |
| `idp-muted` | `--color-text-muted` |
| `idp-brand` / `idp-brand-hover` | `--color-primary` / `-hover` |
| `idp-danger` / `idp-danger-hover` | `--color-danger` / `-hover` |
| `idp-badge-{green,amber,red,blue}-{bg,text}` | tokens de badge |
| `text-idp-header`, `text-idp-cell`, `text-idp-input` | tamanhos |
| `tracking-idp-header`, `tracking-idp-badge` | espaçamentos |
| `rounded-idp-card`, `-input`, `-badge`, `-btn` | raios |

Classes globais (`@layer components`): `.card` (surface + borda + raio card) e `.btn-primary` (fundo brand, texto branco, `px-4 py-2`, raio btn, `text-sm font-medium`, ícone com `gap-2`, hover brand-hover).

---

## 5. Tema (comportamento)

- Dois temas obrigatórios: claro e escuro. Aplicados no `<html>` por `data-theme`.
- A escolha fica guardada no `localStorage`. Chave do CapitalAppy: `idp-theme` (projetos antigos usam outra, como `trilha_theme`).
- O botão de trocar fica no rodapé do menu lateral e mostra o **próximo** tema ("Tema Escuro" no claro, com ícone Moon; "Tema Claro" no escuro, com ícone Sun).
- A troca vale na hora, sem recarregar, para a tela inteira.
- Input e select usam fundo `idp-bg`, e no foco passam para `idp-surface` com borda `idp-brand`.

---

## 6. Estrutura da tela autenticada

```
<div flex, altura da tela, fundo idp-bg>
  <Sidebar />                          ← ocupa espaço real, empurra o conteúdo
  <div flex-1, coluna, min-w-0>
    <Topo />                           ← título da tela
    <main>                             ← conteúdo, com rolagem própria
```

- **A sidebar nunca sobrepõe o painel.** No desktop (largura a partir de 1024px) ela ocupa espaço real no layout, nos 3 modos, e o conteúdo se ajusta. Nenhuma margem fixa no conteúdo.
- Abaixo de 1024px, a sidebar abre por cima do conteúdo, com fundo escuro clicável atrás (seção 9.7).
- **Topo da página:** só o título da tela, à esquerda, mais o botão de menu em tela pequena. O canto superior direito fica vazio: sem nome de usuário, selo, busca ou seletor. O usuário aparece no rodapé do menu lateral.
- Cabeçalho de página (dentro do conteúdo): título 18px/500, subtítulo `text-sm text-idp-muted`, ação principal à direita com `.btn-primary`.
- Rotas de autenticação e rotas públicas não recebem o layout.

---

## 7. Hierarquia de navegação (3 níveis)

| Nível | Componente | Onde |
|---|---|---|
| 1 | Menu lateral | Global, em todas as telas |
| 2 | Abas | Dentro da página, abaixo do título |
| 3 | Subabas | Dentro de uma aba, no painel |

Nomes: use **abas** e **subabas** (não "menu horizontal" nem "submenu"). Os itens de todos os níveis vêm de uma **lista central** (`src/lib/menu.ts`), com: código estável (nunca reaproveitado), rótulo, ícone, rota, nível, código do pai, grupo, selo Beta, desabilitado e somente-admin. Regra: **item pai oculto esconde todos os filhos.** O item de nível 1 sem acesso some do menu; item "em breve" aparece cinza e desabilitado.

Permissões de visibilidade: hoje são binárias (mostra ou não mostra). Os graus "sem acesso, ver, editar" ficam para quando existir a tabela de direitos no banco.

---

## 8. Abas e subabas

Referência: componente `Tabs` do CRMappy (Radix Tabs). Um componente só, com parâmetro de nível.

- Navegação por clique.
- Aba ativa: texto `idp-primary` e traço inferior de 2px em `idp-brand`. Aba inativa: texto `idp-muted`.
- Cada aba tem ícone lucide e rótulo. Suporta `disabled` (cinza, sem hover, sem clique, continua visível) e selo.
- A lista de abas tem borda inferior em `idp-border`.
- Abas (nível 2) têm rota própria (o link leva à aba). Subabas (nível 3) só mudam o estado da tela.
- Quando as abas não cabem, rolagem horizontal, sem quebrar linha.
- No CRMappy, abas e subabas têm o mesmo visual (texto `text-sm`, `px-3 py-2`). A diferença visual do nível 3 ainda não foi decidida (seção 18, item 4).
- Não levar do CRMappy a obrigação de registrar telemetria em cada aba (`track`). É regra daquele produto.

Status: especificação aprovada, **ainda não implementada** no CapitalAppy.

---

## 9. Menu lateral

Referência: Sidebar do CRMappy, com as cores dos tokens do DS. Implementado e aprovado no CapitalAppy (Blocos 6.1 a 6.3).

### 9.1 Modos de exibição

| Modo | Comportamento |
|---|---|
| Automático (padrão) | Abre ao passar o mouse e fecha ao sair, sem atraso (efeito "ímã") |
| Aberto | Sempre aberto |
| Fechado | Sempre recolhido |

- Botão no topo alterna na ordem **auto → aberto → fechado → auto**.
- Ícone do botão por modo: `PanelRight` (auto), `PanelLeft` (aberto), `PanelLeftClose` (fechado).
- A escolha fica guardada no `localStorage`, chave `idp-sidebar-mode`. Primeiro acesso: automático.
- O hook `useThreeWayPanelMode(chave, modoPadrão, modosPermitidos)` é genérico e serve para outros painéis.

### 9.2 Medidas (todas em tokens `--sidebar-*`)

| Item | Valor |
|---|---|
| Largura aberta / recolhida | 220px / 56px |
| Transição da largura e dos itens | 200ms ease-in-out. O texto aparece e some junto com a largura, sem fade próprio |
| Bloco do topo | altura 112px |
| Nome do app | 17px, peso 500, espaçamento -0.03em. Só aparece aberta |
| Botão de recolher | 28px, borda 0.5px, ícone 14px. Recolhida, fica centralizado |
| Título de grupo | 11px, peso 500, espaçamento 0.09em, caixa alta. Some recolhida |
| Item aberto | `px-2.5 py-[6px]`, largura total |
| Item recolhido | 36 × 36px, ícone centralizado, `title` com o rótulo |
| Ícone do item | lucide, 13px aberta e 14px recolhida, traço padrão (2) |
| Distância ícone–texto | 9px |
| Barra lateral do item | 2px, sempre presente na estrutura, transparente quando inativo |
| Selo Beta | 9px, peso 500, some recolhida |

### 9.3 Cores (tokens por tema)

O menu **acompanha o tema**.

| Token | Claro | Escuro |
|---|---|---|
| `--sidebar-bg` | `#FFFFFF` (surface) | `#1A1A1A` |
| `--sidebar-border` | `#E8E6E1` (border) | `rgba(255,255,255,0.08)` |
| `--sidebar-divider` | `#E8E6E1` | `rgba(255,255,255,0.08)` |
| `--sidebar-icon` (repouso) | `#737373` | `#555555` |
| `--sidebar-icon-active` | `#22C55E` | `#22C55E` |
| `--sidebar-item-active-bg` | `#F2F2F2` | `#22221F` |
| `--sidebar-hover-bg` | `#F2F2F2` | `rgba(255,255,255,0.05)` |
| `--sidebar-text-muted` | `#999999` | `#777777` |

- Item ativo: barra de 2px, texto e ícone em `idp-brand`, fundo `--sidebar-item-active-bg`.
- Hover de item inativo: fundo `--sidebar-hover-bg` e texto/ícone verdes.
- Item desabilitado: opacidade 40%, sem clique, `title="Em breve"`.

### 9.4 Grupos e itens

- Grupos: **Menu** (itens do produto) e **Config**. O título do grupo é texto, não clicável.
- Configurações fica **fixa embaixo**, acima do item de tema, e é **visível para todos os usuários**.
- Tooltip quando recolhida: atributo `title` nativo.

### 9.5 Rodapé (ordem fixa)

1. Configurações
2. Linha fina
3. Item de tema (mostra o próximo tema)
4. Linha fina
5. Bloco do usuário

O item de tema fica **entre as duas linhas finas**.

### 9.6 Bloco do usuário

- Mostra só **avatar, nome e ícone de sair**. Nenhuma outra informação (sem "Logado", sem selo de papel).
- Avatar quadrado de cantos arredondados, 24px, com a inicial do **nome** (se não houver nome, do e-mail; se não houver nada, "U"). Cores por tokens neutros.
- Nome: 12px, peso 400. Se não houver nome, mostra o e-mail.
- Ícone `LogOut` de 14px ao lado do nome.
- O bloco inteiro é um único link clicável que faz logout. O texto "Sair do Sistema" não aparece escrito: fica só no `title`.
- Hover: nome e ícone de sair em `idp-danger`.
- Recolhido: só o avatar, centralizado.

### 9.7 Tela pequena (abaixo de 1024px)

- Sidebar fixa à esquerda, 220px, abre por cima com `translate-x`.
- Fundo escuro clicável atrás (`bg-black/50`) fecha o menu.
- Um botão de menu à esquerda do topo da página abre o menu.
- Não há os 3 modos nessa largura, só aberto ou fechado.

### 9.8 Defeitos a não repetir

- Contêiner de rolagem vertical sem `overflow-x: hidden` gera barra de rolagem horizontal (apareceu como setas "<" ">" no rodapé). O miolo do menu sempre leva `overflow-x-hidden`.
- Cor de destaque, vermelho do hover, larguras e alturas escritos direto no código (acontece no CRMappy e na idp_v01). Aqui tudo é token.
- Hook de estado do menu criado e não usado (idp_v01). Um só mecanismo de estado.

---

## 10. Tabelas e listas

Componente padrão: `Table` genérico (idp_v01) / `TabelaIdp` (CapitalAppy).

| Item | Regra |
|---|---|
| Header | 10px, caixa alta, espaçamento 0.06em, cor `idp-muted`, borda inferior 2px `idp-border` |
| Célula | 13.5px, cor `idp-primary` |
| Linha | `padding 14px 20px`, borda inferior 1px `#F0EDE8`, hover `--color-row-hover` |
| Ordenação | Em **todas** as colunas, sem exceção. Ícone de seta animado no hover do header |
| Filtros | Campo de texto abaixo do header para colunas de texto, select para Status |
| Paginação | Seletor de linhas (10/25/50/100) à esquerda, numeração à direita |
| Coluna STATUS | Obrigatória em toda tabela |
| Header da coluna de ações | Vazio, sem texto |
| Estados | Carregando (skeleton com `animate-pulse`) e vazio ("Nenhum registro encontrado") |

### 10.1 Ações de linha

O `<tr>` leva `group`. Os botões ficam invisíveis (`opacity-0`) e aparecem no hover da linha (`group-hover:opacity-100`).

| Ação | Ícone | Cor em repouso | Cor no hover |
|---|---|---|---|
| Abrir detalhe | `SquareArrowOutUpRight` | `idp-muted` | `idp-brand` |
| Editar | `Pencil` | `idp-muted` | `idp-brand` |
| Excluir | `Trash2` | `idp-muted` | `idp-danger` |

Fundo sempre transparente (`hover:bg-transparent`): só a cor do ícone muda. `strokeWidth={1.5}`, `size={15}`, `p-1.5 rounded`.

---

## 11. Campos e formulários

| Item | Regra |
|---|---|
| Fundo | `idp-bg`; no foco, `idp-surface` |
| Borda | `idp-input`; no foco, `idp-brand` (sem anel) |
| Raio | `rounded-idp-input` |
| Padding | `px-3 py-2.5` |
| Fonte | 14px |
| Label | 10px, caixa alta, espaçamento 0.06em, peso 500; campo obrigatório leva asterisco |
| Textarea | `min-h-[80px] resize-y`. Nunca altura fixa, nunca `resize-x` |
| Validação | react-hook-form + zod |
| Interruptor (Switch) | Cartão com título, descrição curta e interruptor verde à direita (padrão da tela de questionário da idp_v01) |
| Select | Radix Select no visual do campo, com seta à direita |

Os detalhes finos de Select, Switch, Tooltip, Metric Card e Progress Bar (medidas e estados) ainda precisam ser levantados no código da idp_v01 (seção 18, item 6).

---

## 12. Painel lateral (Sheet), modais e confirmações

**Criar e editar usam sempre Sheet. Dialog nunca é usado para criar ou editar.** Dialog fica só para o AlertDialog de confirmação de exclusão.

| Operação | Componente |
|---|---|
| Criar | Sheet |
| Editar | Sheet (mesmos campos, preenchidos) |
| Excluir | AlertDialog, botão de confirmar em vermelho |

Estrutura do Sheet: largura de 400px, sem padding no contêiner, em três partes:
1. Cabeçalho fixo: título 20px/500, subtítulo `text-sm text-idp-muted`, borda inferior; botão fechar (X) no canto.
2. Corpo com rolagem própria, `px-6 py-5`, campos com `gap-5`.
3. Rodapé fixo, borda superior: "Cancelar" (texto `idp-muted`) à esquerda do botão primário ("Salvar", "Gerar" etc.).

Regras:
- Overlay `bg-black/50`, **sem** `backdrop-blur`.
- Fecha com Esc e clicando fora.
- Lado de abertura: **direita por padrão**. Vira preferência do usuário em Configurações (esquerda ou direita). Quando abre pela esquerda, abre ao lado da sidebar, sem cobri-la. Status: decidido, ainda não implementado.
- Todo Sheet usa o mesmo componente base, então a mudança de lado vale para todos de uma vez.

---

## 13. Toasts

- Biblioteca sonner, montada uma única vez no topo da árvore: `position="top-right" richColors closeButton`.
- Chamado direto nos hooks de mutação e páginas, para sucesso e erro.
- Pendente: criar um estilo ligado aos tokens do DS. Hoje o visual vem do tema padrão do sonner, que não acompanha o tema do sistema.

---

## 14. Login

Referência: tela de login da idp_v01.
- Centralizado na tela, fundo `idp-bg`.
- Cartão de 400px com `idp-surface`, borda e `rounded-idp-card`.
- Logotipo: quadrado `idp-brand` com o nome do app vindo de `import.meta.env.VITE_APP_NAME` (nunca escrito no código).
- Formulário com react-hook-form + zod: e-mail, senha com botão de mostrar/ocultar, "Lembrar login", link de recuperação de senha, botão primário "Entrar" e botão secundário "Entrar com Magic Link".

**Status: em detalhamento (meta é que o login nunca mais precise de discussão de padrão num prompt — só "construa o login conforme o DeSys").** Comparando CapitalAppy e CRMAppy já aprovados, a estrutura acima bate 1:1 nos dois. Quatro pontos ainda divergem entre as referências e aguardam decisão de FL antes de virarem regra fixa:

1. Texto do link de recuperação de senha: "Redefinir senha" (CapitalAppy) vs. "Esqueci minha senha" (CRMAppy).
2. Cor do asterisco de campo obrigatório: vermelho no CapitalAppy, neutro no CRMAppy — o vermelho aqui esbarra na regra de ouro 5 (vermelho só para destrutivo).
3. Ícone dentro do campo de e-mail: CapitalAppy tem um ícone de escudo (validação?), CRMAppy não tem nenhum.
4. Ícone de mostrar/ocultar senha: os dois produtos usam o ícone oposto para o mesmo estado (senha oculta).

Também ficou confirmado, mas ainda não escrito como regra formal: o link "Não tem uma senha? Crie aqui" aparece só em produtos que liberam autocadastro público (caso do CRMAppy); produtos sem autocadastro (caso do CapitalAppy) não o exibem.

---

## 15. Badges, botões e cores semânticas

- Badge: pílula (`rounded-idp-badge`), 11px, peso 500, caixa alta. Verde = ativo/sucesso, âmbar = atenção, vermelho = inativo/erro, azul = informação.
- Botão primário: `.btn-primary`. Botão secundário: borda `idp-border`, texto `idp-primary`. Cancelar: texto `idp-muted`.
- Botão destrutivo: `idp-danger`, hover `idp-danger-hover`, só para excluir e sair.
- Sem gradientes, sem sombras decorativas (só o anel de foco), sem animações decorativas.

---

## 16. Proibições absolutas

| Nunca | Motivo |
|---|---|
| Peso de fonte 600 ou 700 | Só 400 e 500 |
| Cor, tamanho ou raio escrito direto no código | Tudo por token |
| Verde em uso decorativo | Só ação e estado ativo |
| Vermelho fora do destrutivo | Só excluir e sair |
| Gradientes e sombras decorativas | Visual plano |
| Índigo `#4338CA` ou azul como cor primária | O primário é o verde |
| Fonte DM Sans | A fonte é Inter |
| Nome do produto escrito no código | Usar `import.meta.env.VITE_APP_NAME` |
| `Dialog` para criar ou editar | Usar Sheet |
| `backdrop-blur` no overlay | Overlay `bg-black/50` |
| Textarea com altura fixa | `min-h-[80px] resize-y` |
| Sidebar sobrepondo o painel no desktop | Ela empurra o conteúdo |
| Contêiner de rolagem vertical sem `overflow-x-hidden` | Causa barra horizontal |
| Ler, exibir ou commitar `.env` e `.env.local` | Segredos |
| `execute_sql` para criar ou alterar estrutura do banco | Sempre migração numerada |
| Apagar tabela ou dados em massa por comando direto | Só por consulta gerada para FL copiar e executar |

---

## 17. Convenções de código

### 17.1 Nomes de arquivos

| Tipo | Padrão | Exemplo |
|---|---|---|
| Página | `NomePage.tsx` | `DashboardPage.tsx` |
| Componente de UI | `ui/nome.tsx` | `ui/dialog.tsx` |
| Compartilhado | `shared.camada.Nome.tsx` | `shared.ui.Sidebar.tsx` |
| Serviço | `dominio.service.Nome.ts` | |
| Hook | `dominio.hook.useNome.ts` | |
| Tokens | `src/styles/tokens.css` | |

### 17.2 Cabeçalho obrigatório em todo arquivo gerado

`Projeto` e `Autor` são fixos. Os demais campos são preenchidos com os valores reais do arquivo.

```
/* -- ===================================================
-- Projeto              : <nome do projeto>
-- Código               : <MODULO.CAMADA.Nome>
-- Arquivo              : <caminho do arquivo>
-- Módulo               : <módulo>
-- Versão               : 1.0.0
-- Data/Hora            : AAAA-MM-DD HH:MM America/Sao_Paulo
-- Autor                : FL
-- Objetivo             : <uma frase>
-- Fluxo                : <exemplo: UI → Mutation → Supabase>
-- Dependências         : <lista>
-- Alterações (1.0.0):
--   • [FEAT] <descrição>
-- =================================================== */
```

Tags: `[FEAT]` nova funcionalidade, `[FIX]` correção, `[REFACTOR]` refatoração, `[PERF]` desempenho, `[DOCS]` documentação.

---

## 18. Decisões tomadas ao unir as fontes

| # | Ponto | PDF v1.0 | Skill 1.0.2 / projetos | Decisão da v1.1 |
|---|---|---|---|---|
| 1 | Texto principal no escuro | `#E5E5E5` | `#FFFFFF` (também na idp_v01 e no CRMappy) | `#E5E5E5`, como está no CapitalAppy. **Confirmar com FL** |
| 2 | Cor do menu lateral | Sempre grafite | Branco | Acompanha o tema (seção 9.3) |
| 3 | Largura do menu | 56px recolhido e 220px no hover | Só 56px | 3 modos (seção 9.1) |
| 4 | Diferença visual de abas e subabas | não cobre | CRMappy não diferencia | Mesmo componente; diferença do nível 3 pendente |
| 5 | Sépia | não cobre | 3 temas | Claro e escuro obrigatórios, sépia opcional e sem valores validados para o menu |
| 6 | Detalhe de Select, Switch, Tooltip, Metric Card, Progress Bar | não cobre | A skill aponta para um `references/components.md` que não existe na pasta da skill | Levantar no código da idp_v01 |
| 7 | Rodapé do menu | Configurações, Tema Escuro, Sair do Sistema (vermelho, texto visível) | igual | Configurações, linha, tema, linha, usuário (seção 9.5) |
| 8 | Arquivo do Tailwind | não cobre | Proíbe `.ts` | `.js` ou `.ts` conforme o projeto |
| 9 | Framer Motion | não cobre | Proibido | Não usar em projetos novos |
| 10 | Textarea | Redimensiona com o conteúdo | `min-h-[80px] resize-y` | `min-h-[80px] resize-y` |
| 11 | Canto superior direito do topo | não cobre | A idp_v01 tem uma Topbar com um botão de ação opcional | Vazio no CapitalAppy. Se o botão de ação do topo é permitido nos outros produtos, falta decidir |
| 12 | Nome do usuário | não cobre | CRMappy mostra no rodapé com "Logado"; usa a letra do e-mail | Só avatar, nome e sair; avatar com a inicial do nome |

---

## 19. Kit para iniciar um projeto novo

1. Copiar `tokens.css` (seções 4 e 9.3), a configuração do Tailwind (seção 4.5) e o `index.css` com `.card` e `.btn-primary`.
2. Instalar: `lucide-react`, `sonner`, `react-hook-form`, `zod`, `@hookform/resolvers`, `clsx`, `tailwind-merge`, `tailwindcss-animate` e os pacotes `@radix-ui/*` de Dialog, AlertDialog, Select, Tabs e Tooltip.
3. Criar `src/lib/menu.ts` (lista central, seção 7), o hook `useThreeWayPanelMode` e o tema (seção 5).
4. Montar o layout (seção 6) e o menu lateral (seção 9).
5. Criar o `CLAUDE.md` (modelo abaixo) e `docs/regras-interface.md`.

### Modelo de CLAUDE.md

```
# Regras permanentes do projeto
- Antes de qualquer tarefa, ler docs/regras-interface.md e o DS IDP (docs/DS_IDP_v1.1.md e src/styles/tokens.css).
- A referência manda. Não inventar comportamento. Investigar o código atual (cat, grep) antes de alterar.
- Nunca escrever cor, tamanho ou raio direto no código: sempre token.
- Peso de fonte só 400 e 500.
- Nunca ler nem exibir .env ou .env.local.
- NUNCA fazer git add, commit nem push. O commit é sempre de FL. Ao final, rodar git status e reportar os arquivos alterados.
- Todo bloco termina reportando cada critério de aceite como OK ou FALHOU, com o motivo se falhar.
- Respostas e documentação em português claro, sem termos técnicos desnecessários.
- Aguardar instrução ao terminar.
```

---

## 20. Histórico

| Versão | Data | Mudança |
|---|---|---|
| 1.0 | 2026 | PDF "IDP — Design System CSS": tokens, tipografia, sidebar, tabelas, campos, regras de ouro |
| 1.0.2 | 07/07/2026 | Skill `cognosone-design-system`: Sheet obrigatório, overlay sem blur, textarea flexível, ações de tabela |
| 1.1 | 03/11/2026 | Menu lateral com 3 modos que acompanha o tema e empurra o conteúdo; rodapé com usuário; topo só com título; abas e subabas; lado do painel como preferência; lista central de menu; tema só por tokens; modelo de CLAUDE.md e kit de projeto novo |
| 1.2 | 11/11/2026 | Documento renomeado de "DS IDP" para **DeSys GRS** (Design Systems General Rules & Standards); IDP passa a significar **Identity & Design Product** e segue como prefixo técnico do código, sem mudança nenhuma nos tokens já publicados; seção 14 (Login) marcada como em detalhamento, com os quatro pontos de divergência entre CapitalAppy e CRMAppy registrados, aguardando decisão de FL |
