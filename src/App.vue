<template>
  <!-- ============================================================
       APP.VUE — Componente raiz: orquestra todos os 6 componentes
  ============================================================ -->
  <div id="app-root">

    <!-- ── CABEÇALHO / NAVEGAÇÃO ── -->
    <header class="site-header">
      <div class="container header-inner">
        <div class="brand">
          <span class="brand-logo" aria-hidden="true">🛒</span>
          <span class="brand-name">TechStore</span>
        </div>

        <!-- COMPONENTE 5: DROPDOWN (seletor de idioma / categoria) -->
        <nav class="header-nav" aria-label="Navegação principal">
          <AppDropdown
            icon="🌐"
            placeholder="Idioma"
            :options="languageOptions"
            v-model="selectedLanguage"
            label="Seletor de idioma"
            @select="onLanguageSelect"
          />

          <AppDropdown
            icon="📂"
            placeholder="Categoria"
            :options="categoryOptions"
            label="Seletor de categoria"
            @select="onCategorySelect"
          />
        </nav>

        <!-- Botão mobile menu -->
        <button class="mobile-menu-btn" @click="mobileMenuOpen = !mobileMenuOpen" aria-label="Abrir menu">
          <span />
          <span />
          <span />
        </button>
      </div>

      <!-- Drawer mobile -->
      <transition name="slide-down">
        <div v-if="mobileMenuOpen" class="mobile-menu">
          <div class="container mobile-menu-inner">
            <AppDropdown
              icon="🌐"
              placeholder="Idioma"
              :options="languageOptions"
              label="Seletor de idioma"
              @select="onLanguageSelect"
            />
            <AppDropdown
              icon="📂"
              placeholder="Categoria"
              :options="categoryOptions"
              label="Seletor de categoria"
              @select="onCategorySelect"
            />
          </div>
        </div>
      </transition>
    </header>

    <main>

      <!-- ── HERO ── -->
      <section class="hero">
        <div class="container hero-inner">
          <div class="hero-text">
            <span class="badge badge-primary">✨ Novo em 2026</span>
            <h1>Os melhores produtos de tecnologia</h1>
            <p>Encontre smartphones, notebooks, gadgets e acessórios com os melhores preços e entrega rápida em todo o Brasil.</p>
            <div class="hero-actions">
              <button class="btn btn-primary" @click="toast.success('Bem-vindo à TechStore! 🎉', 'Olá!')">
                Ver Ofertas
              </button>
              <button class="btn btn-secondary" @click="toast.info('Catálogo com mais de 5.000 produtos.', 'Catálogo')">
                Ver Catálogo
              </button>
            </div>
          </div>
          <div class="hero-image" aria-hidden="true">🖥️</div>
        </div>
      </section>

      <!-- ── SEÇÃO: BARRA DE PROGRESSO (métricas da loja) ── -->
      <section class="section">
        <div class="container">
          <div class="section-header">
            <span class="badge badge-primary">Desempenho</span>
            <h2>Nossos Números</h2>
            <p>Acompanhe os indicadores da TechStore em tempo real.</p>
          </div>

          <div class="card">
            <!-- COMPONENTE 3: PROGRESS BAR (4 instâncias) -->
            <div class="progress-list">
              <AppProgressBar
                v-for="metric in metrics"
                :key="metric.label"
                :value="metric.value"
                :label="metric.label"
                :color="metric.color"
                :animated="metric.animated"
                :show-label="true"
              />
            </div>

            <!-- Controle interativo para demonstrar reatividade -->
            <div class="progress-controls">
              <p style="font-size:.85rem; color:var(--color-text-muted); margin-bottom:.5rem;">
                Simule um progresso de upload:
              </p>
              <div class="progress-demo-bar">
                <AppProgressBar
                  :value="uploadProgress"
                  label="Upload de arquivo"
                  color="info"
                  :animated="uploadProgress > 0 && uploadProgress < 100"
                  :show-label="true"
                />
              </div>
              <div class="progress-demo-controls">
                <button class="btn btn-info" :disabled="uploading" @click="startUpload">
                  {{ uploading ? 'Enviando…' : '▶ Simular Upload' }}
                </button>
                <button class="btn btn-secondary" :disabled="uploading" @click="resetUpload">
                  ↺ Reset
                </button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ── SEÇÃO: ABAS (detalhes do produto em destaque) ── -->
      <section class="section" style="background: linear-gradient(135deg,#f8f9ff 60%,#ede9ff);">
        <div class="container">
          <div class="section-header">
            <span class="badge badge-primary">Produto em Destaque</span>
            <h2>TechBook Pro X1</h2>
            <p>Notebook profissional com performance excepcional.</p>
          </div>

          <div class="product-layout">
            <!-- Imagem do produto (lado esquerdo) -->
            <div class="product-image card" aria-hidden="true">
              <div class="product-emoji">💻</div>
              <div class="product-price">
                <span class="price-tag">R$ 4.999<sup>,90</sup></span>
                <span class="badge badge-success">Em estoque</span>
              </div>
              <button
                class="btn btn-primary"
                style="width:100%; justify-content:center; margin-top:.75rem;"
                @click="addToCart"
              >
                🛒 Adicionar ao Carrinho
              </button>
              <button
                class="btn btn-secondary"
                style="width:100%; justify-content:center; margin-top:.5rem;"
                @click="addToWishlist"
              >
                ♡ Lista de Desejos
              </button>
            </div>

            <!-- COMPONENTE 4: ABAS (lado direito) -->
            <div class="product-tabs card">
              <AppTabs
                :tabs="productTabs"
                default-tab="descricao"
                aria-label="Detalhes do produto"
                @tab-change="onTabChange"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- ── SEÇÃO: LISTAGEM DE PRODUTOS + PAGINAÇÃO ── -->
      <section class="section">
        <div class="container">
          <div class="section-header" style="display:flex; align-items:flex-start; justify-content:space-between; flex-wrap:wrap; gap:1rem;">
            <div>
              <span class="badge badge-primary">Catálogo</span>
              <h2>Todos os Produtos</h2>
              <p>Página {{ currentPage }} de {{ totalPages }} — mostrando {{ paginatedProducts.length }} de {{ allProducts.length }} produtos</p>
            </div>
            <!-- Filtro via dropdown embutido -->
            <AppDropdown
              icon="🔀"
              placeholder="Ordenar por"
              :options="sortOptions"
              label="Ordenação"
              @select="onSortChange"
            />
          </div>

          <!-- Grade de produtos -->
          <div class="products-grid">
            <article
              v-for="product in paginatedProducts"
              :key="product.id"
              class="product-card"
              :class="{ 'product-card--featured': product.featured }"
            >
              <span v-if="product.badge" class="product-badge badge" :class="`badge-${product.badgeType || 'primary'}`">
                {{ product.badge }}
              </span>
              <div class="product-card-emoji" aria-hidden="true">{{ product.emoji }}</div>
              <div class="product-card-info">
                <h3 class="product-card-name">{{ product.name }}</h3>
                <p class="product-card-desc">{{ product.description }}</p>
                <div class="product-card-footer">
                  <span class="product-card-price">R$ {{ product.price }}</span>
                  <button
                    class="btn btn-primary"
                    style="padding:.4rem .8rem; font-size:.82rem;"
                    @click="quickAdd(product)"
                  >
                    + Carrinho
                  </button>
                </div>
              </div>
            </article>
          </div>

          <!-- COMPONENTE 2: PAGINAÇÃO -->
          <div class="pagination-wrapper">
            <AppPagination
              :total-pages="totalPages"
              :current-page="currentPage"
              :max-visible="5"
              @page-change="onPageChange"
            />
          </div>
        </div>
      </section>

      <!-- ── SEÇÃO: FAQ (ACORDEÃO) ── -->
      <section class="section" style="background:#f1f0ff;">
        <div class="container">
          <div class="section-header" style="text-align:center;">
            <span class="badge badge-primary">FAQ</span>
            <h2>Perguntas Frequentes</h2>
            <p>Tudo o que você precisa saber sobre a TechStore.</p>
          </div>

          <!-- COMPONENTE 1: ACORDEÃO -->
          <div class="faq-wrapper">
            <AppAccordion
              :items="faqItems"
              :default-open="0"
              @change="onFaqChange"
            />
          </div>
        </div>
      </section>

    </main>

    <!-- ── RODAPÉ ── -->
    <footer class="site-footer">
      <div class="container footer-inner">
        <span>© 2026 TechStore — Atividade Vue.js</span>
        <span style="font-size:.8rem; color:var(--color-text-muted);">
          Desenvolvido com Vue 3 + Vite
        </span>
      </div>
    </footer>

    <!-- COMPONENTE 6: TOAST (montado uma vez, controla fila global) -->
    <AppToast ref="toast" />

  </div>
</template>

<script>
// Importação dos 6 componentes
import AppAccordion  from './components/AppAccordion.vue'
import AppPagination from './components/AppPagination.vue'
import AppProgressBar from './components/AppProgressBar.vue'
import AppTabs       from './components/AppTabs.vue'
import AppDropdown   from './components/AppDropdown.vue'
import AppToast      from './components/AppToast.vue'

/** Dados de produtos fictícios para a listagem */
const PRODUCTS = [
  { id:  1, name: 'Smartphone Nova X12',   emoji: '📱', price: '2.499,90', description: 'Câmera 200MP, bateria 5000mAh, tela AMOLED 6.7".', badge: 'Novo',    badgeType: 'primary' },
  { id:  2, name: 'TechBook Pro X1',        emoji: '💻', price: '4.999,90', description: 'Intel Core Ultra 7, RAM 32GB, SSD 1TB, tela 15.6".', badge: 'Top',    badgeType: 'success', featured: true },
  { id:  3, name: 'Fone ANC Elite',         emoji: '🎧', price: '899,90',  description: 'Cancelamento de ruído ativo, 40h de bateria.',      badge: null },
  { id:  4, name: 'Smartwatch FitPro 4',    emoji: '⌚', price: '1.299,90', description: 'GPS integrado, ECG, SpO2, resistente à água.',       badge: 'Oferta', badgeType: 'error' },
  { id:  5, name: 'Tablet UltraSlim 11',    emoji: '📟', price: '3.199,90', description: 'Tela OLED 11", Snapdragon 8 Gen 3, stylus incluso.', badge: null },
  { id:  6, name: 'Câmera Mirrorless Z7',   emoji: '📷', price: '6.799,90', description: 'Sensor full-frame 45MP, vídeo 8K, estabilização 5 eixos.', badge: null },
  { id:  7, name: 'Mouse Wireless ErgoFit', emoji: '🖱️', price: '349,90',  description: 'Design ergonômico, bateria 12 meses, silencioso.',   badge: null },
  { id:  8, name: 'Teclado Mecânico RGB',   emoji: '⌨️', price: '649,90',  description: 'Switches HotSwap, RGB por tecla, layout ABNT2.',     badge: 'Novo',   badgeType: 'primary' },
  { id:  9, name: 'Monitor 4K UltraWide',   emoji: '🖥️', price: '3.999,90', description: 'IPS 32", 144Hz, HDR600, USB-C 90W.',                badge: null },
  { id: 10, name: 'SSD NVMe 2TB',           emoji: '💾', price: '749,90',  description: 'Leitura 7400MB/s, gravação 6500MB/s, PCIe 5.0.',     badge: 'Oferta', badgeType: 'error' },
  { id: 11, name: 'Roteador Mesh Wi-Fi 7',  emoji: '📡', price: '1.599,90', description: 'Cobertura 600m², 19Gbps, 6GHz, 3 nós inclusos.',     badge: null },
  { id: 12, name: 'Impressora 3D FabMax',   emoji: '🖨️', price: '2.899,90', description: 'Volume 300×300×400mm, multinaterial, auto-nivelamento.', badge: 'Novo', badgeType: 'primary' },
]

export default {
  name: 'App',

  // Registro dos componentes filhos
  components: {
    AppAccordion,
    AppPagination,
    AppProgressBar,
    AppTabs,
    AppDropdown,
    AppToast,
  },

  data() {
    return {
      // ── LAYOUT ──────────────────────────────────────────
      mobileMenuOpen: false,

      // ── DROPDOWN ────────────────────────────────────────
      selectedLanguage: 'pt-BR',

      languageOptions: [
        { value: 'pt-BR', label: '🇧🇷 Português (BR)' },
        { value: 'en-US', label: '🇺🇸 English (US)' },
        { value: 'es-ES', label: '🇪🇸 Español' },
        { value: 'fr-FR', label: '🇫🇷 Français' },
      ],

      categoryOptions: [
        { value: 'smartphones', label: '📱 Smartphones',  icon: '📱' },
        { value: 'notebooks',   label: '💻 Notebooks',    icon: '💻' },
        { value: 'acessorios',  label: '🎧 Acessórios',   icon: '🎧' },
        { value: null,          label: 'Ver tudo',        divider: true },
        { value: 'ofertas',     label: '🔥 Ofertas',      icon: '🔥', danger: false },
      ],

      sortOptions: [
        { value: 'relevancia', label: '⭐ Relevância' },
        { value: 'menor',      label: '💲 Menor preço' },
        { value: 'maior',      label: '💰 Maior preço' },
        { value: 'novo',       label: '🆕 Mais recentes' },
      ],

      // ── PROGRESS BARS ────────────────────────────────────
      metrics: [
        { label: 'Satisfação dos clientes', value: 94, color: 'success',  animated: false },
        { label: 'Pedidos entregues',        value: 88, color: 'primary',  animated: false },
        { label: 'Produtos em estoque',      value: 72, color: 'info',     animated: false },
        { label: 'Meta de vendas (maio)',     value: 61, color: 'warning',  animated: false },
      ],

      uploadProgress: 0,
      uploading:      false,
      uploadTimer:    null,

      // ── PAGINAÇÃO ────────────────────────────────────────
      currentPage:  1,
      itemsPerPage: 6,
      allProducts:  PRODUCTS,

      // ── ABAS ─────────────────────────────────────────────
      productTabs: [
        {
          id:      'descricao',
          label:   'Descrição',
          icon:    '📝',
          content: `<p>O <strong>TechBook Pro X1</strong> é o notebook profissional que você sempre sonhou. Equipado com o processador <strong>Intel Core Ultra 7</strong> de 12ª geração, oferece desempenho excepcional para multitarefas, edição de vídeo e desenvolvimento de software.</p>
                    <ul style="margin:.75rem 0 0 1.25rem; display:flex; flex-direction:column; gap:.4rem;">
                      <li>Processador Intel Core Ultra 7 165H (até 5.0 GHz)</li>
                      <li>RAM 32GB DDR5 (expansível até 64GB)</li>
                      <li>SSD NVMe 1TB PCIe 5.0</li>
                      <li>Tela OLED 15.6" 2.8K 120Hz</li>
                      <li>Bateria 99Wh — até 18h de autonomia</li>
                    </ul>`,
        },
        {
          id:      'especificacoes',
          label:   'Especificações',
          icon:    '⚙️',
          content: `<table class="spec-table">
                      <tbody>
                        <tr><th>CPU</th><td>Intel Core Ultra 7 165H</td></tr>
                        <tr><th>RAM</th><td>32 GB DDR5 5600 MHz</td></tr>
                        <tr><th>Armazenamento</th><td>1 TB SSD NVMe PCIe 5.0</td></tr>
                        <tr><th>GPU</th><td>Intel Arc Graphics + NVIDIA RTX 4060</td></tr>
                        <tr><th>Tela</th><td>15.6" OLED 2.8K (2880×1800) 120Hz</td></tr>
                        <tr><th>Conectividade</th><td>Wi-Fi 7, Bluetooth 5.4, Thunderbolt 4 ×2</td></tr>
                        <tr><th>Sistema Operacional</th><td>Windows 11 Pro</td></tr>
                        <tr><th>Peso</th><td>1.85 kg</td></tr>
                      </tbody>
                    </table>`,
        },
        {
          id:      'avaliacoes',
          label:   'Avaliações',
          icon:    '⭐',
          content: `<div class="reviews">
                      <div class="review-summary">
                        <span class="review-score">4.8</span>
                        <div>
                          <div class="stars">★★★★★</div>
                          <p>Baseado em 1.243 avaliações</p>
                        </div>
                      </div>
                      <div class="review-list">
                        <blockquote class="review-item"><strong>Ana S.</strong> — "Melhor notebook que já tive! A tela OLED é simplesmente incrível para edição de fotos."</blockquote>
                        <blockquote class="review-item"><strong>Carlos M.</strong> — "Performance absurda. Compila projetos grandes em segundos. Recomendo muito!"</blockquote>
                        <blockquote class="review-item"><strong>Fernanda L.</strong> — "Design elegante e bateria que aguenta o dia todo de trabalho. Compra certeira."</blockquote>
                      </div>
                    </div>`,
        },
        {
          id:      'entrega',
          label:   'Entrega',
          icon:    '🚚',
          content: `<p>Frete grátis para todo o Brasil nas compras acima de R$ 299. Prazo estimado de <strong>2 a 7 dias úteis</strong> dependendo da sua região.</p>
                    <ul style="margin:.75rem 0 0 1.25rem; display:flex; flex-direction:column; gap:.4rem;">
                      <li>🟢 Capital SP/RJ: 2 dias úteis</li>
                      <li>🟡 Demais capitais: 3–5 dias úteis</li>
                      <li>🔵 Interior: 5–7 dias úteis</li>
                    </ul>
                    <p style="margin-top:.75rem;">Rastreamento disponível em tempo real após confirmação do pagamento.</p>`,
        },
      ],

      // ── ACORDEÃO (FAQ) ────────────────────────────────────
      faqItems: [
        {
          title:   'Quais são as formas de pagamento aceitas?',
          content: 'Aceitamos cartões de crédito (Visa, Mastercard, Amex) em até 12× sem juros, PIX com 5% de desconto, boleto bancário e carteiras digitais como PayPal e Mercado Pago.',
        },
        {
          title:   'Qual é a política de devolução e troca?',
          content: 'Você tem até 30 dias corridos após o recebimento para solicitar troca ou devolução. O produto deve estar em perfeito estado, sem sinais de uso e na embalagem original. O frete de devolução é por nossa conta.',
        },
        {
          title:   'Os produtos possuem garantia?',
          content: 'Todos os produtos vendidos pela TechStore possuem garantia mínima de 12 meses do fabricante. Produtos selecionados possuem garantia estendida de até 36 meses inclusa no preço.',
        },
        {
          title:   'Como acompanho o meu pedido?',
          content: 'Após a confirmação do pagamento, você receberá um e-mail com o código de rastreamento. O status pode ser acompanhado diretamente no site, na seção "Meus Pedidos", ou pelo aplicativo TechStore.',
        },
        {
          title:   'Vocês entregam para todo o Brasil?',
          content: 'Sim! Entregamos para todos os municípios do Brasil via Correios, Jadlog e transportadoras parceiras. O prazo e o valor do frete são calculados automaticamente no checkout com base no seu CEP.',
        },
        {
          title:   'Como funciona o programa de fidelidade?',
          content: 'A cada R$ 1,00 em compras você acumula 1 TechPonto. Os pontos podem ser trocados por descontos em compras futuras na proporção de 100 pontos = R$ 5,00. Os pontos expiram em 12 meses a partir da data de emissão.',
        },
      ],
    }
  },

  computed: {
    /** Total de páginas com base nos produtos e itens por página */
    totalPages() {
      return Math.ceil(this.allProducts.length / this.itemsPerPage)
    },

    /** Fatia de produtos da página atual */
    paginatedProducts() {
      const start = (this.currentPage - 1) * this.itemsPerPage
      return this.allProducts.slice(start, start + this.itemsPerPage)
    },

    /** Atalho para o serviço de toasts (referência ao componente filho) */
    toast() {
      return this.$refs.toast
    },
  },

  // Lifecycle: inicializa dados e configura listeners
  created() {
    console.log('[App] Aplicação Vue.js criada.')
  },

  mounted() {
    console.log('[App] Aplicação montada no DOM.')
    // Fecha o menu mobile ao redimensionar para desktop
    window.addEventListener('resize', this.onResize)
  },

  beforeUnmount() {
    window.removeEventListener('resize', this.onResize)
    clearInterval(this.uploadTimer)
  },

  methods: {
    // ── CABEÇALHO ─────────────────────────────────────────

    onResize() {
      if (window.innerWidth > 768) this.mobileMenuOpen = false
    },

    // ── DROPDOWN ──────────────────────────────────────────

    onLanguageSelect(option) {
      this.toast?.info(`Idioma alterado para: ${option.label}`, 'Idioma')
    },

    onCategorySelect(option) {
      if (option.value) this.toast?.info(`Categoria: ${option.label}`, 'Filtro aplicado')
    },

    onSortChange(option) {
      this.toast?.info(`Ordenando por: ${option.label}`, 'Ordenação')
    },

    // ── PRODUTO ───────────────────────────────────────────

    addToCart() {
      this.toast?.success('TechBook Pro X1 adicionado ao carrinho! 🛒', 'Carrinho')
    },

    addToWishlist() {
      this.toast?.info('TechBook Pro X1 adicionado à lista de desejos! ♡', 'Lista de Desejos')
    },

    quickAdd(product) {
      this.toast?.success(`${product.name} adicionado ao carrinho!`, 'Carrinho atualizado')
    },

    // ── PAGINAÇÃO ─────────────────────────────────────────

    onPageChange(page) {
      this.currentPage = page
      // Scroll suave até a listagem de produtos
      this.$el.querySelector('.products-grid')?.scrollIntoView({ behavior: 'smooth', block: 'start' })
    },

    // ── ABAS ──────────────────────────────────────────────

    onTabChange(tabId) {
      console.log('[App] Aba ativa:', tabId)
    },

    // ── ACORDEÃO ──────────────────────────────────────────

    onFaqChange(index) {
      console.log('[App] Item FAQ ativo:', index)
    },

    // ── PROGRESS BAR / UPLOAD SIMULADO ───────────────────

    startUpload() {
      if (this.uploading) return
      this.uploading      = true
      this.uploadProgress = 0

      this.uploadTimer = setInterval(() => {
        // Incremento aleatório entre 3 e 12 pontos por tick
        const step = Math.random() * 9 + 3
        this.uploadProgress = Math.min(100, this.uploadProgress + step)

        if (this.uploadProgress >= 100) {
          this.uploadProgress = 100
          this.uploading = false
          clearInterval(this.uploadTimer)
          this.toast?.success('Upload concluído com sucesso! ✅', 'Arquivo enviado')
        }
      }, 220)
    },

    resetUpload() {
      clearInterval(this.uploadTimer)
      this.uploading      = false
      this.uploadProgress = 0
    },
  },
}
</script>

<style>
/* ============================================================
   ESTILOS DO APP.VUE (não escopados — afetam slots/v-html)
   ============================================================ */

/* ── Cabeçalho ── */
.site-header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: rgba(255,255,255,.9);
  backdrop-filter: blur(12px);
  border-bottom: 1px solid var(--color-border);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  height: 64px;
}

.brand {
  display: flex;
  align-items: center;
  gap: .5rem;
  font-weight: 800;
  font-size: 1.2rem;
  color: var(--color-primary);
  white-space: nowrap;
}
.brand-logo { font-size: 1.4rem; }

.header-nav {
  display: flex;
  align-items: center;
  gap: .75rem;
}

.mobile-menu-btn {
  display: none;
  flex-direction: column;
  gap: 5px;
  background: none;
  border: none;
  cursor: pointer;
  padding: 4px;
}
.mobile-menu-btn span {
  display: block;
  width: 24px;
  height: 2px;
  background: var(--color-text);
  border-radius: 2px;
  transition: background var(--transition);
}

.mobile-menu {
  background: var(--color-surface);
  border-top: 1px solid var(--color-border);
  padding: 1rem 0;
}
.mobile-menu-inner {
  display: flex;
  flex-direction: column;
  gap: .75rem;
}

@media (max-width: 640px) {
  .header-nav        { display: none; }
  .mobile-menu-btn   { display: flex; }
}

/* ── Hero ── */
.hero {
  background: linear-gradient(135deg, #6c63ff 0%, #9c93ff 100%);
  color: #fff;
  padding: 4rem 0;
}

.hero-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
}

.hero-text {
  max-width: 560px;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.hero-text h1 { color: #fff; }
.hero-text p  { color: rgba(255,255,255,.85); }

.hero-actions {
  display: flex;
  gap: .75rem;
  flex-wrap: wrap;
}

.hero-actions .btn-primary  { background: #fff; color: var(--color-primary); }
.hero-actions .btn-secondary {
  border-color: rgba(255,255,255,.7);
  color: #fff;
}
.hero-actions .btn-secondary:hover {
  background: rgba(255,255,255,.15);
}

.hero-image {
  font-size: clamp(5rem, 12vw, 9rem);
  flex-shrink: 0;
  filter: drop-shadow(0 8px 24px rgba(0,0,0,.2));
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50%       { transform: translateY(-10px); }
}

@media (max-width: 680px) {
  .hero-inner   { flex-direction: column; text-align: center; }
  .hero-actions { justify-content: center; }
  .hero-image   { font-size: 5rem; }
}

/* ── Progress Bars ── */
.progress-list {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.progress-controls {
  margin-top: 1.75rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--color-border);
}

.progress-demo-bar   { margin-bottom: .75rem; }
.progress-demo-controls {
  display: flex;
  gap: .6rem;
  flex-wrap: wrap;
}

/* ── Layout Produto ── */
.product-layout {
  display: grid;
  grid-template-columns: 280px 1fr;
  gap: 1.5rem;
  align-items: start;
}

@media (max-width: 760px) {
  .product-layout { grid-template-columns: 1fr; }
}

.product-image {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  gap: .75rem;
}

.product-emoji { font-size: 5rem; filter: drop-shadow(0 4px 12px rgba(0,0,0,.15)); }

.product-price {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: .4rem;
}

.price-tag {
  font-size: 1.7rem;
  font-weight: 800;
  color: var(--color-primary);
}
.price-tag sup { font-size: .8rem; vertical-align: super; }

/* ── Abas: conteúdo HTML injetado via v-html ── */
.tab-content p { color: var(--color-text-muted); }
.tab-content ul { margin-top: .5rem; }
.tab-content li { color: var(--color-text-muted); }

.spec-table {
  width: 100%;
  border-collapse: collapse;
  font-size: .9rem;
}
.spec-table th, .spec-table td {
  padding: .55rem .75rem;
  text-align: left;
  border-bottom: 1px solid var(--color-border);
}
.spec-table th {
  width: 40%;
  font-weight: 600;
  color: var(--color-text);
  background: #f8f9ff;
}
.spec-table td { color: var(--color-text-muted); }

.review-summary {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}
.review-score {
  font-size: 3rem;
  font-weight: 800;
  color: var(--color-warning);
  line-height: 1;
}
.stars { font-size: 1.2rem; color: var(--color-warning); }

.review-list { display: flex; flex-direction: column; gap: .75rem; }
.review-item {
  border-left: 3px solid var(--color-primary);
  padding: .5rem .75rem;
  background: #f8f9ff;
  border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
  font-size: .88rem;
  color: var(--color-text-muted);
  margin: 0;
}

/* ── Grade de Produtos ── */
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  gap: 1.25rem;
}

.product-card {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-lg);
  overflow: hidden;
  display: flex;
  flex-direction: column;
  position: relative;
  transition: transform var(--transition), box-shadow var(--transition);
}
.product-card:hover {
  transform: translateY(-3px);
  box-shadow: var(--shadow-md);
}

.product-card--featured {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 2px rgba(108,99,255,.2);
}

.product-badge {
  position: absolute;
  top: .75rem;
  left: .75rem;
  z-index: 1;
}

.product-card-emoji {
  font-size: 3.5rem;
  text-align: center;
  padding: 1.5rem 1rem .75rem;
  background: linear-gradient(135deg, #f8f9ff, #ede9ff);
}

.product-card-info {
  display: flex;
  flex-direction: column;
  gap: .4rem;
  padding: 1rem;
  flex: 1;
}

.product-card-name {
  font-size: .97rem;
  font-weight: 700;
  color: var(--color-text);
}

.product-card-desc {
  font-size: .83rem;
  color: var(--color-text-muted);
  line-height: 1.5;
  flex: 1;
}

.product-card-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: .5rem;
}

.product-card-price {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--color-primary);
}

/* ── Wrapper de Paginação ── */
.pagination-wrapper {
  margin-top: 2rem;
  display: flex;
  justify-content: center;
}

/* ── FAQ ── */
.faq-wrapper {
  max-width: 780px;
  margin: 0 auto;
}

/* ── Rodapé ── */
.site-footer {
  background: var(--color-text);
  color: rgba(255,255,255,.7);
  padding: 1.5rem 0;
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

/* ── Transição do menu mobile ── */
.slide-down-enter-active,
.slide-down-leave-active {
  transition: max-height 0.3s ease, opacity 0.3s ease;
  max-height: 200px;
  overflow: hidden;
}
.slide-down-enter-from,
.slide-down-leave-to {
  max-height: 0;
  opacity: 0;
}
</style>
