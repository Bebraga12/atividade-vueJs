<template>
  <!-- ============================================================
       NOTIFICAÇÃO TOAST — Mensagens temporárias de feedback
       Gerencia uma fila de toasts; cada um some após `duration` ms.
       Uso: chame this.$toast.show({ message, type, duration })
            (serviço global injetado em App.vue via provide/inject)
  ============================================================ -->
  <teleport to="body">
    <div class="toast-container" aria-live="polite" aria-atomic="false">
      <transition-group name="toast-slide" tag="div">
        <div
          v-for="toast in toasts"
          :key="toast.id"
          class="toast"
          :class="`toast--${toast.type}`"
          role="alert"
          @click="dismiss(toast.id)"
        >
          <!-- Ícone do tipo -->
          <span class="toast-icon" aria-hidden="true">{{ icons[toast.type] }}</span>

          <!-- Conteúdo textual -->
          <div class="toast-body">
            <strong v-if="toast.title" class="toast-title">{{ toast.title }}</strong>
            <span class="toast-message">{{ toast.message }}</span>
          </div>

          <!-- Botão fechar -->
          <button
            class="toast-close"
            :aria-label="`Fechar notificação: ${toast.message}`"
            @click.stop="dismiss(toast.id)"
          >
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
              <line x1="18" y1="6" x2="6" y2="18" /><line x1="6" y1="6" x2="18" y2="18" />
            </svg>
          </button>

          <!-- Barra de progresso de duração -->
          <div
            class="toast-progress"
            :style="{ animationDuration: (toast.duration || 4000) + 'ms' }"
          />
        </div>
      </transition-group>
    </div>
  </teleport>
</template>

<script>
let _uid = 0

export default {
  name: 'AppToast',

  data() {
    return {
      /** Fila de toasts ativos */
      toasts: [],

      /** Mapa de ícones por tipo */
      icons: {
        success: '✅',
        error:   '❌',
        warning: '⚠️',
        info:    'ℹ️',
      },
    }
  },

  // Lifecycle: expõe o serviço para o pai via evento, se necessário
  mounted() {
    console.log('[AppToast] Serviço de toasts pronto.')
    // Escuta o evento global no documento para uso sem inject/provide
    window.__toastService = this
  },

  beforeUnmount() {
    delete window.__toastService
  },

  methods: {
    /**
     * Exibe um novo toast.
     * @param {object} options
     * @param {string} options.message   - Texto principal (obrigatório)
     * @param {string} [options.title]   - Título em negrito
     * @param {string} [options.type]    - 'success' | 'error' | 'warning' | 'info'
     * @param {number} [options.duration]- Milissegundos até sumir (padrão: 4000)
     */
    show({ message, title = '', type = 'info', duration = 4000 }) {
      const id = ++_uid
      const toast = { id, message, title, type, duration }

      this.toasts.push(toast)

      // Remove automaticamente após a duração
      setTimeout(() => this.dismiss(id), duration)
    },

    /**
     * Remove o toast pelo id.
     * @param {number} id
     */
    dismiss(id) {
      const index = this.toasts.findIndex(t => t.id === id)
      if (index !== -1) this.toasts.splice(index, 1)
    },

    // ---- Atalhos de tipo ----
    success(message, title = '') { this.show({ message, title, type: 'success' }) },
    error  (message, title = '') { this.show({ message, title, type: 'error'   }) },
    warning(message, title = '') { this.show({ message, title, type: 'warning' }) },
    info   (message, title = '') { this.show({ message, title, type: 'info'    }) },
  },
}
</script>

<style scoped>
/* -------- Contêiner fixo no canto inferior direito -------- */
.toast-container {
  position: fixed;
  bottom: 1.5rem;
  right: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: .6rem;
  z-index: 9999;
  pointer-events: none;
  max-width: min(380px, calc(100vw - 2rem));
}

/* -------- Toast -------- */
.toast {
  pointer-events: all;
  display: flex;
  align-items: flex-start;
  gap: .75rem;
  padding: .9rem 1rem .9rem .9rem;
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  cursor: pointer;
  position: relative;
  overflow: hidden;
  border-left: 4px solid transparent;
  background: var(--color-surface);
  color: var(--color-text);
  transition: transform var(--transition), opacity var(--transition);
}
.toast:hover { transform: translateY(-2px); }

/* Variantes de cor */
.toast--success { border-left-color: var(--color-success); }
.toast--error   { border-left-color: var(--color-error);   }
.toast--warning { border-left-color: var(--color-warning); }
.toast--info    { border-left-color: var(--color-info);    }

/* Ícone */
.toast-icon { font-size: 1.25rem; flex-shrink: 0; padding-top: .05rem; }

/* Corpo */
.toast-body {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: .15rem;
  min-width: 0;
}
.toast-title {
  font-size: .88rem;
  font-weight: 700;
  color: var(--color-text);
}
.toast-message {
  font-size: .87rem;
  color: var(--color-text-muted);
  line-height: 1.4;
  word-break: break-word;
}

/* Botão fechar */
.toast-close {
  flex-shrink: 0;
  width: 20px;
  height: 20px;
  background: none;
  border: none;
  cursor: pointer;
  color: var(--color-text-muted);
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: .6;
  transition: opacity var(--transition);
}
.toast-close:hover { opacity: 1; }
.toast-close svg   { width: 14px; height: 14px; }

/* Barra de progresso de duração */
.toast-progress {
  position: absolute;
  bottom: 0;
  left: 0;
  height: 3px;
  width: 100%;
  background: currentColor;
  opacity: .25;
  animation: toast-timer linear forwards;
  transform-origin: left;
}

@keyframes toast-timer {
  from { transform: scaleX(1); }
  to   { transform: scaleX(0); }
}

/* Cores da barra por variante */
.toast--success .toast-progress { background: var(--color-success); opacity: .5; }
.toast--error   .toast-progress { background: var(--color-error);   opacity: .5; }
.toast--warning .toast-progress { background: var(--color-warning); opacity: .5; }
.toast--info    .toast-progress { background: var(--color-info);    opacity: .5; }

/* -------- Animações da lista -------- */
.toast-slide-enter-active { transition: all 0.3s cubic-bezier(.34,1.56,.64,1); }
.toast-slide-leave-active  { transition: all 0.22s ease; }
.toast-slide-enter-from    { transform: translateX(110%); opacity: 0; }
.toast-slide-leave-to      { transform: translateX(110%); opacity: 0; }

/* -------- Responsividade -------- */
@media (max-width: 480px) {
  .toast-container {
    bottom: 0;
    right: 0;
    left: 0;
    max-width: 100%;
    border-radius: 0;
  }
  .toast {
    border-radius: 0;
    border-left: none;
    border-top: 4px solid transparent;
  }
  .toast--success { border-top-color: var(--color-success); }
  .toast--error   { border-top-color: var(--color-error);   }
  .toast--warning { border-top-color: var(--color-warning); }
  .toast--info    { border-top-color: var(--color-info);    }
}
</style>
