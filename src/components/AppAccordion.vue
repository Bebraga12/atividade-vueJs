<template>
  <!-- ============================================================
       ACORDEÃO — Seções expansíveis/colapsáveis (FAQ)
       Recebe: items (Array de { title, content })
       Comportamento: apenas um item aberto por vez
  ============================================================ -->
  <div class="accordion" role="list">
    <div
      v-for="(item, index) in items"
      :key="index"
      class="accordion-item"
      :class="{ 'is-open': activeIndex === index }"
      role="listitem"
    >
      <!-- Cabeçalho clicável -->
      <button
        class="accordion-header"
        :aria-expanded="activeIndex === index"
        :aria-controls="`accordion-panel-${index}`"
        @click="toggle(index)"
      >
        <span class="accordion-title">{{ item.title }}</span>
        <!-- Ícone rotaciona via CSS quando aberto -->
        <span class="accordion-icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
            <polyline points="6 9 12 15 18 9" />
          </svg>
        </span>
      </button>

      <!-- Painel de conteúdo com animação via max-height -->
      <div
        :id="`accordion-panel-${index}`"
        class="accordion-panel"
        role="region"
      >
        <div class="accordion-body">
          <p>{{ item.content }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppAccordion',

  // Props recebidas do componente pai
  props: {
    items: {
      type: Array,
      required: true,
      // Cada item deve ter title e content
      validator: (val) => val.every(i => i.title && i.content),
    },
    // Permite que o pai defina qual item começa aberto (-1 = nenhum)
    defaultOpen: {
      type: Number,
      default: 0,
    },
  },

  data() {
    return {
      // Índice do item atualmente expandido (null = nenhum)
      activeIndex: this.defaultOpen >= 0 ? this.defaultOpen : null,
    }
  },

  // Lifecycle hook: loga ao montar para demonstração
  mounted() {
    console.log('[AppAccordion] Montado com', this.items.length, 'itens.')
  },

  methods: {
    /**
     * Alterna o item clicado.
     * Se o item clicado já está aberto, fecha (activeIndex → null).
     * Caso contrário, abre o item e fecha qualquer outro aberto.
     * @param {number} index - índice do item clicado
     */
    toggle(index) {
      this.activeIndex = this.activeIndex === index ? null : index
      // Emite evento para o pai saber qual item está ativo
      this.$emit('change', this.activeIndex)
    },
  },
}
</script>

<style scoped>
/* -------- Contêiner -------- */
.accordion {
  display: flex;
  flex-direction: column;
  gap: .6rem;
}

/* -------- Item -------- */
.accordion-item {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  overflow: hidden;
  transition: box-shadow var(--transition);
}

.accordion-item.is-open {
  box-shadow: var(--shadow-md);
  border-color: var(--color-primary);
}

/* -------- Cabeçalho -------- */
.accordion-header {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 1rem 1.25rem;
  background: none;
  border: none;
  cursor: pointer;
  text-align: left;
  color: var(--color-text);
  gap: 1rem;
  transition: background var(--transition);
}

.accordion-header:hover {
  background: #f1f0ff;
}

.accordion-title {
  font-size: .97rem;
  font-weight: 600;
  flex: 1;
}

/* -------- Ícone de seta -------- */
.accordion-icon {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  color: var(--color-primary);
  transition: transform var(--transition);
}

/* Rotaciona 180° quando aberto */
.accordion-item.is-open .accordion-icon {
  transform: rotate(180deg);
}

/* -------- Painel (animação via max-height + grid) -------- */
.accordion-panel {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 0.3s ease;
}

.accordion-item.is-open .accordion-panel {
  grid-template-rows: 1fr;
}

.accordion-body {
  overflow: hidden;
  padding: 0 1.25rem;
}

.accordion-item.is-open .accordion-body {
  padding: 0 1.25rem 1.1rem;
}

.accordion-body p {
  font-size: .92rem;
  line-height: 1.7;
}
</style>
