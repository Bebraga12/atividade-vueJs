<template>
  <!-- ============================================================
       PAGINAÇÃO — Navegação entre páginas
       Props:  totalPages, currentPage, maxVisible
       Emits:  page-change(pageNumber)
  ============================================================ -->
  <nav class="pagination" role="navigation" aria-label="Paginação">

    <!-- Botão Anterior -->
    <button
      class="page-btn page-btn--nav"
      :disabled="currentPage === 1"
      :aria-label="`Ir para a página ${currentPage - 1}`"
      @click="goTo(currentPage - 1)"
    >
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
        <polyline points="15 18 9 12 15 6" />
      </svg>
    </button>

    <!-- Primeira página (sempre visível) -->
    <button
      v-if="showFirstEllipsis"
      class="page-btn"
      :class="{ 'page-btn--active': currentPage === 1 }"
      @click="goTo(1)"
    >1</button>

    <!-- Reticências à esquerda -->
    <span v-if="showFirstEllipsis" class="page-ellipsis">…</span>

    <!-- Páginas do intervalo visível -->
    <button
      v-for="page in visiblePages"
      :key="page"
      class="page-btn"
      :class="{ 'page-btn--active': currentPage === page }"
      :aria-current="currentPage === page ? 'page' : undefined"
      @click="goTo(page)"
    >{{ page }}</button>

    <!-- Reticências à direita -->
    <span v-if="showLastEllipsis" class="page-ellipsis">…</span>

    <!-- Última página (sempre visível) -->
    <button
      v-if="showLastEllipsis"
      class="page-btn"
      :class="{ 'page-btn--active': currentPage === totalPages }"
      @click="goTo(totalPages)"
    >{{ totalPages }}</button>

    <!-- Botão Próxima -->
    <button
      class="page-btn page-btn--nav"
      :disabled="currentPage === totalPages"
      :aria-label="`Ir para a página ${currentPage + 1}`"
      @click="goTo(currentPage + 1)"
    >
      <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
        <polyline points="9 18 15 12 9 6" />
      </svg>
    </button>

    <!-- Informação textual da página atual -->
    <span class="page-info">
      Página <strong>{{ currentPage }}</strong> de <strong>{{ totalPages }}</strong>
    </span>
  </nav>
</template>

<script>
export default {
  name: 'AppPagination',

  props: {
    /** Total de páginas disponíveis */
    totalPages: {
      type: Number,
      required: true,
      validator: (v) => v > 0,
    },
    /** Página atualmente selecionada */
    currentPage: {
      type: Number,
      required: true,
    },
    /** Quantas páginas mostrar no centro (sem contar 1ª e última) */
    maxVisible: {
      type: Number,
      default: 5,
    },
  },

  // Nenhum estado local aqui: a fonte da verdade está no pai via props
  emits: ['page-change'],

  // Computed properties para calcular o intervalo de páginas visíveis
  computed: {
    /**
     * Lista de páginas a exibir entre as reticências.
     * Centraliza a página atual dentro do range maxVisible.
     */
    visiblePages() {
      const half  = Math.floor(this.maxVisible / 2)
      let start   = Math.max(1, this.currentPage - half)
      let end     = Math.min(this.totalPages, start + this.maxVisible - 1)

      // Ajusta início se chegou perto do fim
      if (end - start < this.maxVisible - 1) {
        start = Math.max(1, end - this.maxVisible + 1)
      }

      const pages = []
      for (let i = start; i <= end; i++) pages.push(i)
      return pages
    },

    showFirstEllipsis() {
      return this.visiblePages[0] > 1
    },

    showLastEllipsis() {
      return this.visiblePages[this.visiblePages.length - 1] < this.totalPages
    },
  },

  // Lifecycle hook
  created() {
    console.log('[AppPagination] Criado. Total de páginas:', this.totalPages)
  },

  methods: {
    /**
     * Navega para a página indicada, se válida.
     * Emite 'page-change' com o número da página.
     * @param {number} page
     */
    goTo(page) {
      if (page < 1 || page > this.totalPages || page === this.currentPage) return
      this.$emit('page-change', page)
    },
  },
}
</script>

<style scoped>
/* -------- Contêiner -------- */
.pagination {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: .35rem;
}

/* -------- Botão de página -------- */
.page-btn {
  min-width: 36px;
  height: 36px;
  padding: 0 .6rem;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-sm);
  background: var(--color-surface);
  color: var(--color-text);
  font-size: .88rem;
  font-weight: 500;
  cursor: pointer;
  transition: background var(--transition), border-color var(--transition), color var(--transition);
}

.page-btn:hover:not(:disabled):not(.page-btn--active) {
  background: #ede9ff;
  border-color: var(--color-primary);
  color: var(--color-primary);
}

/* Estado ativo (página atual) */
.page-btn--active {
  background: var(--color-primary);
  border-color: var(--color-primary);
  color: #fff;
  cursor: default;
  font-weight: 700;
}

/* Botões de navegação (seta) */
.page-btn--nav svg {
  width: 16px;
  height: 16px;
}

/* Desabilitado */
.page-btn:disabled {
  opacity: .38;
  cursor: not-allowed;
}

/* Reticências */
.page-ellipsis {
  min-width: 36px;
  height: 36px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  color: var(--color-text-muted);
  user-select: none;
}

/* Informação de página */
.page-info {
  margin-left: .5rem;
  font-size: .82rem;
  color: var(--color-text-muted);
  white-space: nowrap;
}

/* -------- Responsividade -------- */
@media (max-width: 480px) {
  .page-btn { min-width: 32px; height: 32px; font-size: .82rem; }
  .page-info { width: 100%; text-align: center; margin-left: 0; margin-top: .25rem; }
}
</style>
