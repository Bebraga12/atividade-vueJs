# 🛒 TechStore

> Interface moderna de e-commerce construída com **Vue 3** + **Vite**, focada em componentes reutilizáveis, responsividade e experiência do usuário.

![Vue 3](https://img.shields.io/badge/Vue-3.x-42b883?style=flat-square&logo=vue.js)
![Vite](https://img.shields.io/badge/Vite-5.x-646cff?style=flat-square&logo=vite)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

---

## ✨ Funcionalidades

- **6 componentes Vue reutilizáveis** com props, eventos e estado local
- Layout **100% responsivo** — mobile, tablet e desktop
- Animações e transições nativas do Vue (`<transition>`, `<transition-group>`)
- Sem dependências de UI externas — CSS puro com variáveis customizadas

---

## 🧩 Componentes

### `AppAccordion`
Seções expansíveis com abertura exclusiva e transição via `grid-template-rows`.

```vue
<AppAccordion :items="faqItems" :default-open="0" @change="onFaqChange" />
```

| Prop | Tipo | Descrição |
|---|---|---|
| `items` | `Array<{ title, content }>` | Itens do acordeão |
| `defaultOpen` | `Number` | Índice aberto por padrão (`-1` = nenhum) |

| Evento | Payload | Descrição |
|---|---|---|
| `change` | `index \| null` | Índice do item ativo |

---

### `AppPagination`
Navegação entre páginas com range dinâmico, reticências e indicação da página atual.

```vue
<AppPagination
  :total-pages="totalPages"
  :current-page="currentPage"
  :max-visible="5"
  @page-change="onPageChange"
/>
```

| Prop | Tipo | Descrição |
|---|---|---|
| `totalPages` | `Number` | Total de páginas |
| `currentPage` | `Number` | Página ativa |
| `maxVisible` | `Number` | Máximo de botões visíveis |

| Evento | Payload | Descrição |
|---|---|---|
| `page-change` | `Number` | Número da página clicada |

---

### `AppProgressBar`
Indicador de progresso de 0–100% com cores configuráveis e animação shimmer.

```vue
<AppProgressBar
  :value="94"
  label="Satisfação dos clientes"
  color="success"
  :animated="true"
  :show-label="true"
/>
```

| Prop | Tipo | Valores | Padrão |
|---|---|---|---|
| `value` | `Number` | `0–100` | — |
| `label` | `String` | — | `''` |
| `color` | `String` | `primary \| success \| warning \| error \| info \| auto` | `primary` |
| `animated` | `Boolean` | — | `false` |
| `showLabel` | `Boolean` | — | `true` |

---

### `AppTabs`
Painéis com indicador deslizante e transição de conteúdo.

```vue
<AppTabs
  :tabs="productTabs"
  default-tab="descricao"
  @tab-change="onTabChange"
/>
```

| Prop | Tipo | Descrição |
|---|---|---|
| `tabs` | `Array<{ id, label, icon?, content }>` | Definição das abas |
| `defaultTab` | `String` | `id` da aba inicial |
| `ariaLabel` | `String` | Rótulo acessível do grupo |

| Evento | Payload | Descrição |
|---|---|---|
| `tab-change` | `String` | `id` da aba selecionada |

---

### `AppDropdown`
Menu suspenso com seleção de opções, item ativo destacado e fechamento ao clicar fora (diretiva `v-click-outside`).

```vue
<AppDropdown
  icon="🌐"
  placeholder="Idioma"
  :options="languageOptions"
  v-model="selectedLanguage"
  @select="onLanguageSelect"
/>
```

| Prop | Tipo | Descrição |
|---|---|---|
| `options` | `Array<{ value, label, icon?, divider?, danger? }>` | Itens do menu |
| `placeholder` | `String` | Texto quando nenhum item está selecionado |
| `icon` | `String` | Emoji/ícone no botão trigger |
| `modelValue` | `String \| Number` | Suporte a `v-model` |

| Evento | Payload | Descrição |
|---|---|---|
| `select` | `option` | Objeto da opção clicada |
| `update:modelValue` | `value` | Para `v-model` |

---

### `AppToast`
Fila de notificações temporárias com tipos, barra de progresso de duração e dismiss manual.

```vue
<!-- Montar uma vez no App.vue -->
<AppToast ref="toast" />

<!-- Disparar de qualquer método -->
this.$refs.toast.success('Operação realizada!', 'Sucesso')
this.$refs.toast.error('Algo deu errado.', 'Erro')
this.$refs.toast.warning('Atenção!', 'Aviso')
this.$refs.toast.info('Saiba mais.', 'Info')

<!-- Ou via método genérico -->
this.$refs.toast.show({ message, title, type, duration })
```

| Tipo | Aparência |
|---|---|
| `success` | Borda verde + ✅ |
| `error` | Borda vermelha + ❌ |
| `warning` | Borda âmbar + ⚠️ |
| `info` | Borda azul + ℹ️ |

---

## 📐 Arquitetura

```
src/
├── main.js                  # Instância Vue + montagem
├── App.vue                  # Componente raiz / orquestrador
├── assets/
│   └── main.css             # Design tokens (CSS vars) + utilitários
└── components/
    ├── AppAccordion.vue
    ├── AppDropdown.vue
    ├── AppPagination.vue
    ├── AppProgressBar.vue
    ├── AppTabs.vue
    └── AppToast.vue
```

Cada componente é **auto-contido**: template, lógica e estilos escopados em um único `.vue`.

---

## 📱 Responsividade

| Breakpoint | Layout |
|---|---|
| `> 1024px` | Grid 3 colunas, header completo, produto + abas lado a lado |
| `768–1024px` | Grid 2 colunas, ajuste de tipografia |
| `< 768px` | Coluna única, menu hambúrguer, toast na borda inferior |

---

## 🚀 Instalação e uso

```bash
# Instalar dependências
npm install

# Desenvolvimento (http://localhost:5173)
npm run dev

# Build de produção → dist/
npm run build

# Pré-visualizar o build
npm run preview
```

**Requisitos:** Node.js ≥ 18

---

## 🛠 Stack

- [Vue 3](https://vuejs.org/) — Options API, `<transition>`, `<teleport>`, diretivas customizadas
- [Vite 5](https://vitejs.dev/) — bundler e dev server
- CSS puro — variáveis customizadas, `clamp()`, Grid e Flexbox

---

## 📄 Licença

MIT © 2026 TechStore
