<template>
  <!-- ============================================================
       ABAS (TABS) — Conteúdo organizado em painéis selecionáveis
       Props:  tabs (Array de { id, label, content, icon? })
       Emits:  tab-change(tabId)
  ============================================================ -->
  <div class="tabs-container">

    <!-- Lista de abas (nav) -->
    <div class="tabs-nav" role="tablist" :aria-label="ariaLabel">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        class="tab-btn"
        :class="{ 'tab-btn--active': activeTab === tab.id }"
        role="tab"
        :aria-selected="activeTab === tab.id"
        :aria-controls="`tabpanel-${tab.id}`"
        :id="`tab-${tab.id}`"
        @click="selectTab(tab.id)"
      >
        <!-- Ícone opcional -->
        <span v-if="tab.icon" class="tab-icon" aria-hidden="true">{{ tab.icon }}</span>
        {{ tab.label }}
      </button>

      <!-- Indicador animado sob a aba ativa -->
      <div class="tab-indicator" :style="indicatorStyle"></div>
    </div>

    <!-- Painéis de conteúdo -->
    <div class="tabs-panels">
      <transition name="tab-fade" mode="out-in">
        <div
          :key="activeTab"
          class="tab-panel"
          role="tabpanel"
          :id="`tabpanel-${activeTab}`"
          :aria-labelledby="`tab-${activeTab}`"
        >
          <!-- Renderiza slot ou conteúdo da prop -->
          <slot :name="activeTab">
            <!-- Fallback: exibe o campo 'content' da prop -->
            <div
              v-if="activeTabData"
              v-html="activeTabData.content"
              class="tab-content"
            />
          </slot>
        </div>
      </transition>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppTabs',

  props: {
    /**
     * Array de abas.
     * Cada item: { id: string, label: string, content: string, icon?: string }
     */
    tabs: {
      type: Array,
      required: true,
    },
    /** Aba aberta por padrão (usa o id da primeira se não informado) */
    defaultTab: {
      type: String,
      default: null,
    },
    /** Rótulo ARIA do grupo de abas */
    ariaLabel: {
      type: String,
      default: 'Navegação por abas',
    },
  },

  emits: ['tab-change'],

  data() {
    return {
      // Estado local: qual aba está ativa
      activeTab: this.defaultTab ?? (this.tabs[0]?.id || null),
      // Posição do indicador sublinhar
      indicatorLeft:  0,
      indicatorWidth: 0,
    }
  },

  computed: {
    /** Retorna os dados da aba ativa */
    activeTabData() {
      return this.tabs.find(t => t.id === this.activeTab) || null
    },

    /** Estilo inline do indicador animado */
    indicatorStyle() {
      return {
        left:  this.indicatorLeft  + 'px',
        width: this.indicatorWidth + 'px',
      }
    },
  },

  // Lifecycle: posiciona o indicador assim que o componente é montado no DOM
  mounted() {
    console.log('[AppTabs] Montado. Aba ativa:', this.activeTab)
    this.$nextTick(this.updateIndicator)
  },

  methods: {
    /**
     * Seleciona a aba clicada.
     * @param {string} id - id da aba
     */
    selectTab(id) {
      if (this.activeTab === id) return
      this.activeTab = id
      this.$emit('tab-change', id)
      this.$nextTick(this.updateIndicator)
    },

    /**
     * Recalcula a posição e largura do indicador sublinhado
     * com base no botão ativo no DOM.
     */
    updateIndicator() {
      const activeBtn = this.$el.querySelector('.tab-btn--active')
      if (!activeBtn) return
      const nav = this.$el.querySelector('.tabs-nav')
      const navRect = nav.getBoundingClientRect()
      const btnRect = activeBtn.getBoundingClientRect()
      this.indicatorLeft  = btnRect.left - navRect.left
      this.indicatorWidth = btnRect.width
    },
  },
}
</script>

<style scoped>
/* -------- Contêiner -------- */
.tabs-container {
  display: flex;
  flex-direction: column;
}

/* -------- Barra de navegação -------- */
.tabs-nav {
  display: flex;
  position: relative;
  border-bottom: 2px solid var(--color-border);
  overflow-x: auto;
  scrollbar-width: none;   /* Firefox */
  -ms-overflow-style: none;
}
.tabs-nav::-webkit-scrollbar { display: none; }

/* -------- Botão de aba -------- */
.tab-btn {
  display: inline-flex;
  align-items: center;
  gap: .4rem;
  padding: .75rem 1.1rem;
  border: none;
  background: none;
  font-size: .9rem;
  font-weight: 500;
  color: var(--color-text-muted);
  cursor: pointer;
  white-space: nowrap;
  transition: color var(--transition);
  position: relative;
  z-index: 1;
}

.tab-btn:hover {
  color: var(--color-primary);
}

.tab-btn--active {
  color: var(--color-primary);
  font-weight: 700;
}

.tab-icon {
  font-size: 1rem;
}

/* -------- Indicador animado -------- */
.tab-indicator {
  position: absolute;
  bottom: -2px;
  height: 3px;
  background: var(--color-primary);
  border-radius: 3px 3px 0 0;
  transition: left 0.25s cubic-bezier(0.4,0,0.2,1),
              width 0.25s cubic-bezier(0.4,0,0.2,1);
}

/* -------- Painel -------- */
.tabs-panels {
  padding: 1.5rem 0 0;
}

.tab-content {
  font-size: .94rem;
  line-height: 1.75;
  color: var(--color-text-muted);
}

/* -------- Transição de conteúdo -------- */
.tab-fade-enter-active,
.tab-fade-leave-active {
  transition: opacity 0.2s ease, transform 0.2s ease;
}
.tab-fade-enter-from {
  opacity: 0;
  transform: translateY(6px);
}
.tab-fade-leave-to {
  opacity: 0;
  transform: translateY(-4px);
}
</style>
