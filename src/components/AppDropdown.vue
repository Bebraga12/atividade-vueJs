<template>
  <!-- ============================================================
       MENU SUSPENSO (DROPDOWN) — Lista de opções revelada ao clicar
       Props:  options (Array), label, placeholder, icon
       Emits:  select(option)
  ============================================================ -->
  <div class="dropdown" ref="dropdownEl" v-click-outside="close">

    <!-- Botão que abre/fecha o dropdown -->
    <button
      class="dropdown-trigger"
      :class="{ 'dropdown-trigger--open': isOpen }"
      :aria-expanded="isOpen"
      aria-haspopup="listbox"
      @click="toggle"
    >
      <!-- Ícone customizável via prop -->
      <span v-if="icon" class="dropdown-trigger-icon" aria-hidden="true">{{ icon }}</span>

      <!-- Texto do botão: label ou opção selecionada -->
      <span class="dropdown-trigger-text">
        {{ selectedLabel || placeholder }}
      </span>

      <!-- Seta indicadora -->
      <span class="dropdown-arrow" :class="{ 'dropdown-arrow--up': isOpen }" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5">
          <polyline points="6 9 12 15 18 9" />
        </svg>
      </span>
    </button>

    <!-- Lista de opções com transição -->
    <transition name="dropdown-fade">
      <ul
        v-if="isOpen"
        class="dropdown-menu"
        role="listbox"
        :aria-label="label"
      >
        <li
          v-for="option in options"
          :key="option.value"
          class="dropdown-item"
          :class="{
            'dropdown-item--selected': selected === option.value,
            'dropdown-item--divider':  option.divider,
            'dropdown-item--danger':   option.danger,
          }"
          role="option"
          :aria-selected="selected === option.value"
          @click="select(option)"
        >
          <span v-if="option.icon" class="item-icon" aria-hidden="true">{{ option.icon }}</span>
          <span class="item-label">{{ option.label }}</span>
          <!-- Check para item selecionado -->
          <span v-if="selected === option.value" class="item-check" aria-hidden="true">✓</span>
        </li>
      </ul>
    </transition>
  </div>
</template>

<script>
export default {
  name: 'AppDropdown',

  // Diretiva customizada: fecha ao clicar fora
  directives: {
    'click-outside': {
      mounted(el, binding) {
        el._clickOutsideHandler = (event) => {
          if (!el.contains(event.target)) {
            binding.value()
          }
        }
        document.addEventListener('click', el._clickOutsideHandler, true)
      },
      unmounted(el) {
        document.removeEventListener('click', el._clickOutsideHandler, true)
      },
    },
  },

  props: {
    /**
     * Opções do menu.
     * Cada item: { value, label, icon?, divider?, danger? }
     */
    options: {
      type: Array,
      required: true,
    },
    /** Rótulo descritivo (acessibilidade) */
    label: {
      type: String,
      default: 'Menu de opções',
    },
    /** Texto exibido quando nenhuma opção está selecionada */
    placeholder: {
      type: String,
      default: 'Selecione uma opção',
    },
    /** Emoji ou texto de ícone para o botão */
    icon: {
      type: String,
      default: '',
    },
    /** Valor inicial pré-selecionado */
    modelValue: {
      type: [String, Number],
      default: null,
    },
  },

  emits: ['select', 'update:modelValue'],

  data() {
    return {
      /** Controla visibilidade do menu */
      isOpen: false,
      /** Valor da opção selecionada */
      selected: this.modelValue,
    }
  },

  computed: {
    /** Texto da opção atualmente selecionada */
    selectedLabel() {
      const opt = this.options.find(o => o.value === this.selected)
      return opt ? opt.label : ''
    },
  },

  // Lifecycle
  created() {
    console.log('[AppDropdown] Criado com', this.options.length, 'opções.')
  },

  methods: {
    /** Alterna abertura/fechamento */
    toggle() {
      this.isOpen = !this.isOpen
    },

    /** Fecha o dropdown */
    close() {
      this.isOpen = false
    },

    /**
     * Seleciona uma opção e fecha o menu.
     * Emite 'select' com o objeto da opção
     * e 'update:modelValue' para suporte a v-model.
     * @param {{ value, label }} option
     */
    select(option) {
      if (option.divider) return
      this.selected = option.value
      this.isOpen   = false
      this.$emit('select', option)
      this.$emit('update:modelValue', option.value)
    },
  },
}
</script>

<style scoped>
/* -------- Contêiner relativo (ancora o menu absoluto) -------- */
.dropdown {
  position: relative;
  display: inline-block;
}

/* -------- Botão trigger -------- */
.dropdown-trigger {
  display: inline-flex;
  align-items: center;
  gap: .5rem;
  padding: .6rem 1rem;
  background: var(--color-surface);
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-sm);
  font-size: .9rem;
  font-weight: 500;
  color: var(--color-text);
  cursor: pointer;
  transition: border-color var(--transition), box-shadow var(--transition);
  white-space: nowrap;
  min-width: 180px;
}

.dropdown-trigger:hover,
.dropdown-trigger--open {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(108,99,255,.15);
}

.dropdown-trigger-icon { font-size: 1.1rem; }

.dropdown-trigger-text {
  flex: 1;
  text-align: left;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* -------- Seta -------- */
.dropdown-arrow {
  flex-shrink: 0;
  width: 18px;
  height: 18px;
  color: var(--color-text-muted);
  transition: transform var(--transition);
}
.dropdown-arrow--up { transform: rotate(180deg); }

/* -------- Menu flutuante -------- */
.dropdown-menu {
  position: absolute;
  top: calc(100% + 6px);
  left: 0;
  min-width: 100%;
  background: var(--color-surface);
  border: 1.5px solid var(--color-border);
  border-radius: var(--radius-md);
  box-shadow: var(--shadow-lg);
  list-style: none;
  padding: .4rem 0;
  z-index: 1000;
  overflow: hidden;
}

/* -------- Item -------- */
.dropdown-item {
  display: flex;
  align-items: center;
  gap: .55rem;
  padding: .6rem 1rem;
  font-size: .9rem;
  color: var(--color-text);
  cursor: pointer;
  transition: background var(--transition);
}

.dropdown-item:hover {
  background: #f1f0ff;
  color: var(--color-primary);
}

.dropdown-item--selected {
  background: #ede9ff;
  color: var(--color-primary);
  font-weight: 600;
}

.dropdown-item--danger {
  color: var(--color-error);
}
.dropdown-item--danger:hover {
  background: #fee2e2;
  color: var(--color-error);
}

.dropdown-item--divider {
  border-top: 1px solid var(--color-border);
  margin-top: .3rem;
  padding-top: .6rem;
  cursor: default;
}

.item-icon  { font-size: 1rem; }
.item-label { flex: 1; }
.item-check {
  font-size: .75rem;
  font-weight: 700;
  color: var(--color-primary);
}

/* -------- Transição -------- */
.dropdown-fade-enter-active,
.dropdown-fade-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
}
.dropdown-fade-enter-from,
.dropdown-fade-leave-to {
  opacity: 0;
  transform: translateY(-6px) scale(0.97);
}
</style>
