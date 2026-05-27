<template>
  <!-- ============================================================
       BARRA DE PROGRESSO — Indicador visual de 0 a 100%
       Props:  value (0-100), label, color, showLabel, animated
  ============================================================ -->
  <div class="progress-wrapper">
    <!-- Rótulo superior -->
    <div v-if="label || showLabel" class="progress-meta">
      <span v-if="label" class="progress-label">{{ label }}</span>
      <span v-if="showLabel" class="progress-value">{{ clampedValue }}%</span>
    </div>

    <!-- Trilha da barra -->
    <div
      class="progress-track"
      role="progressbar"
      :aria-valuenow="clampedValue"
      aria-valuemin="0"
      aria-valuemax="100"
      :aria-label="label || 'Progresso'"
    >
      <!-- Preenchimento dinâmico -->
      <div
        class="progress-fill"
        :class="['progress-fill--' + resolvedColor, { 'progress-fill--animated': animated }]"
        :style="{ width: clampedValue + '%' }"
      >
        <!-- Valor dentro da barra (só quando há espaço) -->
        <span v-if="showLabel && clampedValue > 12" class="progress-inner-label">
          {{ clampedValue }}%
        </span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'AppProgressBar',

  props: {
    /** Valor do progresso de 0 a 100 */
    value: {
      type: Number,
      required: true,
      validator: (v) => v >= 0 && v <= 100,
    },
    /** Texto descritivo exibido acima da barra */
    label: {
      type: String,
      default: '',
    },
    /**
     * Cor da barra.
     * Valores aceitos: 'primary' | 'success' | 'warning' | 'error' | 'info'
     */
    color: {
      type: String,
      default: 'primary',
    },
    /** Exibe o percentual como texto */
    showLabel: {
      type: Boolean,
      default: true,
    },
    /** Ativa a animação de "onda" na barra */
    animated: {
      type: Boolean,
      default: false,
    },
  },

  // Lifecycle hook: loga o valor inicial
  mounted() {
    console.log(`[AppProgressBar] "${this.label}" montado com valor: ${this.value}%`)
  },

  computed: {
    /** Garante que o valor fique entre 0 e 100 */
    clampedValue() {
      return Math.min(100, Math.max(0, this.value))
    },

    /**
     * Cor dinâmica com base no valor quando color='auto',
     * ou usa a cor passada via prop.
     */
    resolvedColor() {
      if (this.color !== 'auto') return this.color
      if (this.clampedValue >= 80) return 'success'
      if (this.clampedValue >= 50) return 'primary'
      if (this.clampedValue >= 25) return 'warning'
      return 'error'
    },
  },
}
</script>

<style scoped>
/* -------- Wrapper -------- */
.progress-wrapper {
  display: flex;
  flex-direction: column;
  gap: .35rem;
}

/* -------- Linha de meta (label + valor) -------- */
.progress-meta {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  gap: .5rem;
}

.progress-label {
  font-size: .88rem;
  font-weight: 600;
  color: var(--color-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.progress-value {
  font-size: .82rem;
  font-weight: 700;
  color: var(--color-text-muted);
  white-space: nowrap;
}

/* -------- Trilha -------- */
.progress-track {
  height: 12px;
  background: #e9ecef;
  border-radius: 999px;
  overflow: hidden;
}

/* -------- Preenchimento -------- */
.progress-fill {
  height: 100%;
  border-radius: 999px;
  display: flex;
  align-items: center;
  justify-content: flex-end;
  transition: width 0.6s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

/* Cores */
.progress-fill--primary { background: var(--color-primary); }
.progress-fill--success { background: var(--color-success); }
.progress-fill--warning { background: var(--color-warning); }
.progress-fill--error   { background: var(--color-error);   }
.progress-fill--info    { background: var(--color-info);    }

/* Animação de "onda" */
.progress-fill--animated::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(
    90deg,
    transparent 0%,
    rgba(255,255,255,0.35) 50%,
    transparent 100%
  );
  animation: shimmer 1.6s infinite;
}

@keyframes shimmer {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(200%); }
}

/* Texto dentro da barra */
.progress-inner-label {
  font-size: .68rem;
  font-weight: 700;
  color: #fff;
  padding-right: .45rem;
  position: relative;
  z-index: 1;
  text-shadow: 0 1px 2px rgba(0,0,0,.25);
}
</style>
