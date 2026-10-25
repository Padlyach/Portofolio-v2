<template>
  <div class="max-w-7xl mx-auto flex flex-col relative">

    <!-- ==================== NAVBAR ==================== -->
    <nav
      class="gpu-fix fixed inset-x-0 top-0 z-[98] w-full backdrop-blur-md transition-all duration-300"
      :class="
        isScrolled
          ? 'bg-[#0d0d0d]/90 shadow-[0_4px_24px_-4px_rgba(255,255,255,0.08)] border-b border-white/10'
          : 'bg-[#121212]/80 border-b border-transparent'
      "
    >
      <div class="max-w-7xl mx-auto px-5">

        <div
          class="container mx-auto flex flex-wrap items-center justify-between transition-all duration-300"
          :class="isScrolled ? 'py-2' : 'py-4'"
        >

          <!-- ==================== BRAND ==================== -->
          <a
            href="#home"
            class="flex brand-link"
            @click="handleNavClick"
          >
            <span
              class="brand-typing self-center text-lg text-zinc-200 font-semibold hover:text-white"
            >
              <span
                class="brand-typing-placeholder"
                aria-hidden="true"
              >
                Fadhly Achmad
              </span>

              <span class="brand-typing-text">
                Fadhly Achmad
              </span>
            </span>
          </a>

          <!-- ==================== RIGHT AREA ==================== -->
          <div class="flex md:order-2 items-center gap-2">

            <!-- GitHub -->
            <div class="flex md:order-2">
              <a
                href="https://github.com/Padlyach"
                target="_blank"
                rel="noopener noreferrer"
                class="icon-btn flex items-center justify-center w-9 h-9"
                aria-label="GitHub"
              >
                <svg
                  class="w-6 h-6 text-white"
                  fill="currentColor"
                  viewBox="0 0 24 24"
                >
                  <path
                    d="M12 2C6.48 2 2 6.58 2 12.26c0 4.5 2.87 8.32 6.84 9.67.5.09.68-.22.68-.48 0-.24-.01-.87-.01-1.7-2.78.62-3.37-1.36-3.37-1.36-.45-1.18-1.1-1.5-1.1-1.5-.9-.63.07-.62.07-.62 1 .07 1.53 1.05 1.53 1.05.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.07 0-1.12.38-2.03 1.01-2.75-.1-.26-.44-1.3.1-2.7 0 0 .83-.27 2.73 1.02A9.18 9.18 0 0 1 12 6.84c.84.004 1.68.11 2.47.32 1.9-1.29 2.73-1.02 2.73-1.02.54 1.4.2 2.44.1 2.7.63.72 1.01 1.63 1.01 2.75 0 3.94-2.34 4.81-4.57 5.07.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.8 0 .27.18.58.69.48A10.01 10.01 0 0 0 22 12.26C22 6.58 17.52 2 12 2Z"
                  />
                </svg>
              </a>
            </div>

            <!-- Mobile Burger -->
            <button
              type="button"
              class="burger-btn md:hidden"
              :class="{ 'burger-btn-open': mobileMenuOpen }"
              @click="mobileMenuOpen = !mobileMenuOpen"
              aria-controls="mobile-menu-3"
              :aria-expanded="mobileMenuOpen"
              aria-label="Toggle navigation menu"
            >
              <span class="burger-line"></span>
              <span class="burger-line"></span>
              <span class="burger-line"></span>
            </button>
          </div>

          <!-- ==================== NAVIGATION ==================== -->
          <div
            id="mobile-menu-3"
            class="md:flex justify-between items-center w-full md:w-auto md:order-1 mobile-dropdown"
            :class="{ 'mobile-dropdown-open': mobileMenuOpen }"
          >
            <ul
              ref="navPillList"
              class="mobile-dropdown-list nav-pill-container flex-col md:flex-row flex md:space-x-1 mt-4 md:mt-0 md:text-sm md:font-medium"
            >

              <!-- Sliding Active Indicator -->
              <span
                ref="pillIndicator"
                class="nav-pill-indicator"
                aria-hidden="true"
              ></span>

              <li
                v-for="link in navLinks"
                :key="link.href"
              >
                <a
                  :href="link.href"
                  class="nav-link mobile-nav-link"
                  :class="{
                    'router-link-exact-active': activeSection === getSectionId(link.href)
                  }"
                  @click="handleNavClick"
                >
                  {{ link.name }}
                </a>
              </li>

            </ul>
          </div>

        </div>
      </div>
    </nav>

    <!-- ==================== MAIN CONTENT ==================== -->
    <div class="scroll-container">

      <!-- HOME -->
      <section
        id="home"
        class="min-h-screen pt-28 section designer-section"
      >
        <HomeView />

        <div class="w-full flex justify-center items-center mt-20">
          <div class="animate-bounce">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6 text-gray-300"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M19 14l-7 7m0 0l-7-7m7 7V3"
              />
            </svg>
          </div>
        </div>
      </section>

      <!-- ABOUT -->
      <section
        id="about"
        class="min-h-screen pt-10 section designer-section"
      >
        <div class="section-header">
          <h2 class="section-title">
            About Me
          </h2>

          <h4
            class="text-base font-normal text-transparent bg-clip-text bg-gradient-to-r from-slate-100 to-zinc-400"
          >
            Sebuah pengenalan singkat, keterampilan saya, dan alat yang saya gunakan untuk membangun pengalaman digital yang indah.
          </h4>
        </div>

        <AboutView />
      </section>

      <!-- PORTFOLIO -->
      <section
        id="portfolio"
        class="min-h-screen pt-10 section designer-section"
      >
        <div class="section-header">
          <h2 class="section-title">
            Portfolio
          </h2>

          <h4
            class="text-base font-normal text-transparent bg-clip-text bg-gradient-to-r from-slate-100 to-zinc-400"
          >
            Sebuah pameran karya terpilih, proyek, dan solusi kreatif saya.
          </h4>
        </div>

        <PortfolioView />
      </section>

      <!-- SERTIFIKAT -->
      <section
        id="sertifikat"
        class="min-h-screen pt-20 section designer-section"
      >
        <div class="section-header">
          <h2 class="section-title">
            Certificates
          </h2>

          <h4
            class="text-base font-normal text-transparent bg-clip-text bg-gradient-to-r from-slate-100 to-zinc-400"
          >
            Sertifikat dan pencapaian saya, yang menunjukkan komitmen saya terhadap pembelajaran dan pertumbuhan.
          </h4>
        </div>

        <div class="certificates-gallery flex flex-wrap justify-center gap-6 py-8">
          <img
            v-for="img in certificateImages"
            :key="img"
            :src="img"
            class="certificate-img shadow-xl rounded-2xl"
            alt="Certificate"
          />
        </div>

        <SertifikatView />
      </section>

      <!-- CONTACT -->
      <section
        id="contact"
        class="min-h-screen pt-10 section designer-section"
      >
        <div class="section-header">
          <h2 class="section-title">
            Contact
          </h2>

          <h4
            class="text-base font-normal text-transparent bg-clip-text bg-gradient-to-r from-slate-100 to-zinc-400"
          >
            Mari terhubung! Hubungi kami untuk berkolaborasi, bertanya, atau sekadar menyapa.
          </h4>
        </div>

        <ContactView />
      </section>

    </div>

    <!-- ==================== MOBILE BOTTOM NAV ==================== -->
    <footer
      class="gpu-fix block md:hidden fixed bottom-0 left-0 w-full right-0 pt-2 rounded-t-3xl border border-[#383838] bg-[#121212] bg-opacity-95 backdrop-blur-md backdrop-opacity-90 z-[999] pointer-events-auto"
    >
      <nav class="flex justify-around py-3 text-xs">

        <a
          v-for="link in navLinksWithIcons"
          :key="'m-' + link.href"
          :href="link.href"
          class="nav-link mobile-tab-link text-gray-300"
          :class="{
            'router-link-exact-active':
              activeSection === getSectionId(link.href)
          }"
          @click="handleNavClick"
        >
          <span
            class="mobile-tab-icon-circle"
            v-html="link.icon"
          ></span>

          <span class="mobile-tab-label">
            {{ link.name }}
          </span>
        </a>

      </nav>
    </footer>

  </div>

  <!-- ==================== DESKTOP FOOTER ==================== -->
  <footer
    class="relative z-50 bg-dark-gradient text-gray-300 mt-20 pt-14 pb-8 simple-footer w-full overflow-hidden"
  >

    <!-- Decorative glow -->
    <div class="footer-glow footer-glow-1"></div>
    <div class="footer-glow footer-glow-2"></div>

    <div
      class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-3 gap-12 relative px-6"
    >

      <!-- ABOUT -->
      <div class="md:col-span-1">

        <h3 class="footer-title">
          About Us
        </h3>

        <p class="footer-desc">
          Fadhly Achmad is a passionate designer & developer crafting digital experiences with soul. Let's build something unforgettable together.
        </p>

        <div class="flex space-x-3 mt-5">

          <!-- GitHub -->
          <a
            href="https://github.com/Padlyach"
            target="_blank"
            rel="noopener noreferrer"
            class="footer-social"
            aria-label="GitHub"
          >
            <svg
              class="footer-icon"
              viewBox="0 0 24 24"
            >
              <path
                d="M12 2C6.48 2 2 6.58 2 12.26c0 4.5 2.87 8.32 6.84 9.67.5.09.68-.22.68-.48 0-.24-.01-.87-.01-1.7-2.78.62-3.37-1.36-3.37-1.36-.45-1.18-1.1-1.5-1.1-1.5-.9-.63.07-.62.07-.62 1 .07 1.53 1.05 1.53 1.05.89 1.56 2.34 1.11 2.91.85.09-.66.35-1.11.63-1.37-2.22-.26-4.56-1.14-4.56-5.07 0-1.12.38-2.03 1.01-2.75-.1-.26-.44-1.3.1-2.7 0 0 .83-.27 2.73 1.02A9.18 9.18 0 0 1 12 6.84c.84.004 1.68.11 2.47.32 1.9-1.29 2.73-1.02 2.73-1.02.54 1.4.2 2.44.1 2.7.63.72 1.01 1.63 1.01 2.75 0 3.94-2.34 4.81-4.57 5.07.36.32.68.94.68 1.9 0 1.37-.01 2.47-.01 2.8 0 .27.18.58.69.48A10.01 10.01 0 0 0 22 12.26C22 6.58 17.52 2 12 2Z"
                fill="currentColor"
              />
            </svg>
          </a>

          <!-- LinkedIn -->
          <a
            href="https://www.linkedin.com/in/fadhly-achmad/"
            target="_blank"
            rel="noopener noreferrer"
            class="footer-social"
            aria-label="LinkedIn"
          >
            <svg
              class="footer-icon"
              viewBox="0 0 24 24"
            >
              <path
                d="M7.5 9h2v6h-2V9zm1-2a1 1 0 1 1 0-2 1 1 0 0 1 0 2zm3 2h2v.8c.28-.5.98-1.3 2.02-1.3C17.5 8.5 18 9.4 18 11.1V15h-2v-3c0-.7-.01-1.6-1-1.6s-1.1.8-1.1 1.6V15h-2V9zM2 4v16h20V4H2z"
                fill="currentColor"
              />
            </svg>
          </a>

          <!-- Instagram -->
          <a
            href="https://instagram.com/jio"
            target="_blank"
            rel="noopener noreferrer"
            class="footer-social"
            aria-label="Instagram"
          >
            <svg
              class="footer-icon"
              viewBox="0 0 24 24"
              fill="currentColor"
            >
              <path
                d="M12 2.16c3.2 0 3.58.01 4.85.07 1.17.05 1.8.25 2.23.41.56.22.96.48 1.38.9.42.42.68.82.9 1.38.16.42.36 1.06.41 2.23.06 1.27.07 1.65.07 4.85s-.01 3.58-.07 4.85c-.05 1.17-.25 1.8-.41 2.23-.22.56-.48.96-.9 1.38-.42.42-.82.68-1.38.9-.42.16-1.06.36-2.23.41-1.27.06-1.65.07-4.85.07s-3.58-.01-4.85-.07c-1.17-.05-1.8-.25-2.23-.41-.56-.22-.96-.48-1.38-.9-.42-.42-.68-.82-.9-1.38-.16-.42-.36-1.06-.41-2.23C2.17 15.58 2.16 15.2 2.16 12s.01-3.58.07-4.85c.05-1.17.25-1.8.41-2.23.22-.56.48-.96.9-1.38.42-.42.82-.68 1.38-.9.42-.16 1.06-.36 2.23-.41C8.42 2.17 8.8 2.16 12 2.16zm0-2.16C8.74 0 8.33.01 7.05.07 5.78.13 4.9.33 4.14.63c-.79.31-1.46.72-2.13 1.38C1.35 2.68.94 3.35.63 4.14.33 4.9.13 5.78.07 7.05.01 8.33 0 8.74 0 12s.01 3.67.07 4.95c.06 1.27.26 2.15.56 2.91.31.79.72 1.46 1.38 2.13.67.66 1.34 1.07 2.13 1.38.76.3 1.64.5 2.91.56C8.33 23.99 8.74 24 12 24s3.67-.01 4.95-.07c1.27-.06 2.15-.26 2.91-.56.79-.31 1.46-.72 2.13-1.38.66-.67 1.07-1.34 1.38-2.13.3-.76.5-1.64.56-2.91.06-1.28.07-1.69.07-4.95s-.01-3.67-.07-4.95c-.06-1.27-.26-2.15-.56-2.91-.31-.79-.72-1.46-1.38-2.13C20.32 1.35 19.65.94 18.86.63c-.76-.3-1.64-.5-2.91-.56C14.67.01 14.26 0 12 0z"
              />

              <path
                d="M12 5.84A6.16 6.16 0 1 0 18.16 12 6.16 6.16 0 0 0 12 5.84zm0 10.16A4 4 0 1 1 16 12a4 4 0 0 1-4 4zm6.41-10.4a1.44 1.44 0 1 1-1.44-1.44 1.44 1.44 0 0 1 1.44 1.44z"
              />
            </svg>
          </a>

        </div>
      </div>

      <!-- NAVIGATION -->
      <div class="md:col-span-1">

        <h3 class="footer-title">
          Navigation
        </h3>

        <div class="footer-links-grid">

          <a
            href="#home"
            class="footer-nav-btn"
            @click="handleNavClick"
          >
            Home
          </a>

          <a
            href="#about"
            class="footer-nav-btn"
            @click="handleNavClick"
          >
            About
          </a>

          <a
            href="#portfolio"
            class="footer-nav-btn"
            @click="handleNavClick"
          >
            Portfolio
          </a>

          <a
            href="#sertifikat"
            class="footer-nav-btn"
            @click="handleNavClick"
          >
            Certificates
          </a>

          <a
            href="#contact"
            class="footer-nav-btn col-span-2 md:col-span-1"
            @click="handleNavClick"
          >
            Contact
          </a>

        </div>
      </div>

      <!-- CONTACT -->
      <div class="md:col-span-1">

        <h3 class="footer-title">
          Get in Touch
        </h3>

        <p class="footer-desc">
          Let's collaborate on your next project. Reach out on social media for a quick chat.
        </p>

        <div class="mt-4 space-y-3 text-sm text-gray-400">

          <div class="footer-contact-link footer-contact-static">

            <span class="footer-contact-icon">
              <svg
                class="w-4 h-4"
                fill="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  d="M12 12c2.21 0 4-1.79 4-4s-1.79-4-4-4-4 1.79-4 4 1.79 4 4 4zm0 2c-2.67 0-8 1.34-8 4v2h16v-2c0-2.66-5.33-4-8-4z"
                />
              </svg>
            </span>

            <span>
              Fadhly Achmad
            </span>

          </div>

        </div>

        <div class="mt-6">
          <a
            href="#contact"
            class="footer-btn-contact"
            @click="handleNavClick"
          >
            Contact Me
          </a>
        </div>

      </div>

    </div>
  </footer>
</template>

<script>
import HomeView from './views/HomeView.vue'
import AboutView from './views/AboutView.vue'
import PortfolioView from './views/PortfolioView.vue'
import SertifikatView from './views/SertifikatView.vue'
import ContactView from './views/ContactView.vue'

export default {
  name: 'App',

  components: {
    HomeView,
    AboutView,
    PortfolioView,
    SertifikatView,
    ContactView
  },

  data() {
    return {
      mobileMenuOpen: false,

      isScrolled: false,

      activeSection: 'home',

      navLinks: [
        {
          name: 'Home',
          href: '#home'
        },
        {
          name: 'About',
          href: '#about'
        },
        {
          name: 'Portfolio',
          href: '#portfolio'
        },
        {
          name: 'Sertifikat',
          href: '#sertifikat'
        },
        {
          name: 'Contact',
          href: '#contact'
        }
      ],

      navLinksWithIcons: [
        {
          name: 'Home',
          href: '#home',
          icon: `
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <path d="M3 10.5 12 3l9 7.5"/>
              <path d="M5 9.5V21h14V9.5"/>
            </svg>
          `
        },

        {
          name: 'About',
          href: '#about',
          icon: `
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <circle cx="12" cy="8" r="3.2"/>
              <path d="M5 21c1.2-4 4-6 7-6s5.8 2 7 6"/>
            </svg>
          `
        },

        {
          name: 'Portfolio',
          href: '#portfolio',
          icon: `
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <rect x="3.5" y="7" width="17" height="12" rx="2"/>
              <path d="M8.5 7V5.5A1.5 1.5 0 0 1 10 4h4a1.5 1.5 0 0 1 1.5 1.5V7"/>
            </svg>
          `
        },

        {
          name: 'Sertifikat',
          href: '#sertifikat',
          icon: `
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <circle cx="12" cy="9" r="5.5"/>
              <path d="M8.5 13.5 7 21l5-2.5 5 2.5-1.5-7.5"/>
            </svg>
          `
        },

        {
          name: 'Contact',
          href: '#contact',
          icon: `
            <svg
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="1.8"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <rect x="3" y="5" width="18" height="14" rx="2"/>
              <path d="m4 7 8 6 8-6"/>
            </svg>
          `
        }
      ],

      certificateImages: [
        '/images/certificate1.png',
        '/images/certificate2.png',
        '/images/certificate3.png'
      ]
    }
  },

  mounted() {
    this.initNavbarScrollShrink()
    this.initScrollSpy()
    this.initSectionAnimations()

    this.$nextTick(() => {
      this.updatePillIndicator()
    })

    window.addEventListener(
      'resize',
      this.updatePillIndicator,
      { passive: true }
    )
  },

  methods: {

    /* =====================================================
       GET SECTION ID
       ===================================================== */

    getSectionId(href) {
      return href.replace('#', '')
    },


    /* =====================================================
       NAVIGATION CLICK
       ===================================================== */

    handleNavClick(event) {
      const href = event.currentTarget.getAttribute('href')

      if (!href || !href.startsWith('#')) {
        return
      }

      event.preventDefault()

      const target = document.querySelector(href)

      if (!target) {
        return
      }

      this.mobileMenuOpen = false

      const navbarOffset = 80

      const targetPosition =
        target.getBoundingClientRect().top +
        window.scrollY -
        navbarOffset

      window.scrollTo({
        top: Math.max(0, targetPosition),
        behavior: 'smooth'
      })

      this.activeSection = this.getSectionId(href)

      this.$nextTick(() => {
        this.updatePillIndicator()
      })
    },


    /* =====================================================
       NAVBAR SCROLL
       ===================================================== */

    initNavbarScrollShrink() {
      const onScroll = () => {
        this.isScrolled = window.scrollY > 8
      }

      onScroll()

      window.addEventListener(
        'scroll',
        onScroll,
        { passive: true }
      )

      this._onScrollShrink = onScroll
    },


    /* =====================================================
       ACTIVE PILL INDICATOR
       ===================================================== */

    updatePillIndicator() {
      const list = this.$refs.navPillList
      const indicator = this.$refs.pillIndicator

      if (!list || !indicator) {
        return
      }

      /*
       * Cari link aktif berdasarkan class yang dibuat
       * oleh Vue.
       */
      const activeLink = list.querySelector(
        '.mobile-nav-link.router-link-exact-active'
      )

      if (!activeLink) {
        indicator.style.opacity = '0'
        return
      }

      const li = activeLink.parentElement

      if (!li) {
        indicator.style.opacity = '0'
        return
      }

      /*
       * Gunakan offsetLeft + offsetWidth.
       *
       * Ini jauh lebih stabil daripada mengubah
       * left berkali-kali ketika scroll.
       */
      indicator.style.opacity = '1'
      indicator.style.width = `${li.offsetWidth}px`
      indicator.style.transform =
        `translate3d(${li.offsetLeft}px, 0, 0)`
    },


    /* =====================================================
       SCROLL SPY
       ===================================================== */

    initScrollSpy() {
      const sections =
        document.querySelectorAll('.designer-section')

      if (!sections.length) {
        return
      }

      const onSpy = () => {
        const scrollPosition =
          window.scrollY + window.innerHeight * 0.35

        let currentSection = this.activeSection

        sections.forEach((section) => {
          const sectionTop = section.offsetTop
          const sectionBottom =
            sectionTop + section.offsetHeight

          if (
            scrollPosition >= sectionTop &&
            scrollPosition < sectionBottom
          ) {
            currentSection = section.id
          }
        })

        /*
         * Jika sudah mendekati bagian paling bawah,
         * paksa Contact menjadi active.
         */
        const documentBottom =
          window.innerHeight + window.scrollY >=
          document.documentElement.scrollHeight - 80

        if (documentBottom) {
          currentSection = 'contact'
        }

        if (currentSection !== this.activeSection) {
          this.activeSection = currentSection

          this.$nextTick(() => {
            this.updatePillIndicator()
          })
        } else {
          this.updatePillIndicator()
        }
      }

      window.addEventListener(
        'scroll',
        onSpy,
        { passive: true }
      )

      this._onScrollSpy = onSpy

      onSpy()
    },


    /* =====================================================
       SECTION ANIMATION
       ===================================================== */

    initSectionAnimations() {
      const sections =
        document.querySelectorAll('.designer-section')

      if (!sections.length) {
        return
      }

      const observer =
        new window.IntersectionObserver(
          (entries) => {
            entries.forEach((entry) => {
              if (entry.isIntersecting) {
                entry.target.classList.add(
                  'designer-visible'
                )
              } else {
                entry.target.classList.remove(
                  'designer-visible'
                )
              }
            })
          },
          {
            threshold: 0.15
          }
        )

      sections.forEach((section) => {
        observer.observe(section)
      })

      this._sectionObserver = observer
    }
  },

  beforeUnmount() {

    if (this._onScrollShrink) {
      window.removeEventListener(
        'scroll',
        this._onScrollShrink
      )
    }

    if (this._onScrollSpy) {
      window.removeEventListener(
        'scroll',
        this._onScrollSpy
      )
    }

    window.removeEventListener(
      'resize',
      this.updatePillIndicator
    )

    if (this._sectionObserver) {
      this._sectionObserver.disconnect()
    }
  }
}
</script>

<style>

/* =========================================================
   GPU FIX
   ========================================================= */

.gpu-fix {
  transform: translateZ(0);
  -webkit-transform: translateZ(0);
  backface-visibility: hidden;
  -webkit-backface-visibility: hidden;
}


/* =========================================================
   GLOBAL
   ========================================================= */

*,
*::before,
*::after {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: 'Poppins', sans-serif;
  background: hsl(0, 0%, 7%);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
  min-height: 100vh;
}


/* =========================================================
   SCROLLBAR
   ========================================================= */

::-webkit-scrollbar {
  width: 5px;
  height: 5px;
}

::-webkit-scrollbar-track {
  background: hsl(240, 1%, 17%);
  border-radius: 5px;
}

::-webkit-scrollbar-thumb {
  background: #71717a;
  border-radius: 5px;
}

::-webkit-scrollbar-button {
  width: 20px;
}


/* =========================================================
   SCROLL CONTAINER
   ========================================================= */

.scroll-container {
  scroll-behavior: smooth;
}


/* =========================================================
   SECTIONS
   ========================================================= */

.section {
  opacity: 0;
  transform: translate3d(0, 20px, 0);
  transition:
    opacity 0.6s ease-out,
    transform 0.6s cubic-bezier(0.22, 1, 0.36, 1);
  will-change: opacity, transform;
}

.section.designer-visible {
  opacity: 1;
  transform: translate3d(0, 0, 0);
}


/* =========================================================
   SECTION HEADER
   ========================================================= */

.section-header {
  text-align: center;
  margin-bottom: 2.5rem;
  padding-top: 5rem;
  opacity: 0.85;
}

.section-title {
  font-size: 2.5rem;
  font-weight: 800;
  letter-spacing: 0.05em;
  color: #e4e4e7;
  margin-bottom: 0.5rem;
  text-shadow:
    0 2px 16px rgba(255, 255, 255, 0.35),
    0 1px 0 #fff;
}


/* =========================================================
   CERTIFICATE
   ========================================================= */

.certificate-img {
  width: 320px;
  max-width: 90vw;
  height: auto;
  border: 3px solid #71717a;
  background: #18181b;
  object-fit: cover;
  margin-bottom: 1.5rem;
  box-shadow:
    0 8px 32px 0 rgba(255, 255, 255, 0.25);
  transition:
    transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
}

.certificate-img:hover {
  transform: scale(1.05);
}

.certificates-gallery {
  margin-bottom: 2rem;
}


/* =========================================================
   COLORS
   ========================================================= */

:root {
  --color-dark-bg-start: #1a1a1e;
  --color-dark-bg-end: #232327;
  --color-primary-accent: #d4d4d8;
  --color-secondary-accent: #a1a1aa;
  --color-text-base: #e0e0e0;
  --color-text-secondary: #bdbdbd;
}


/* =========================================================
   NAVBAR
   ========================================================= */

nav {
  position: relative;
}


/* =========================================================
   BRAND
   ========================================================= */

.brand-link {
  flex-shrink: 0;
}

.brand-typing {
  position: relative;
  display: inline-block;
  vertical-align: bottom;
  line-height: 1.4;
}

.brand-typing-placeholder {
  visibility: hidden;
  white-space: nowrap;
  pointer-events: none;
}

.brand-typing-text {
  position: absolute;
  left: 0;
  top: 0;

  display: inline-block;

  overflow: hidden;
  white-space: nowrap;

  max-width: 13ch;

  border-right: 2px solid #d4d4d8;

  will-change: width;
  transform: translateZ(0);
  -webkit-transform: translateZ(0);

  animation:
    brandTypingLoop
    6s
    cubic-bezier(0.65, 0, 0.35, 1)
    infinite,

    brandCaretBlink
    0.8s
    step-end
    infinite;
}

@keyframes brandTypingLoop {

  0% {
    width: 0;
  }

  8% {
    width: 0;
  }

  45% {
    width: 13ch;
  }

  65% {
    width: 13ch;
  }

  95% {
    width: 0;
  }

  100% {
    width: 0;
  }
}

@keyframes brandCaretBlink {

  0%,
  100% {
    border-color: transparent;
  }

  50% {
    border-color: #d4d4d8;
  }
}


/* =========================================================
   GITHUB BUTTON
   ========================================================= */

.icon-btn {
  border-radius: 9999px;

  transition:
    background-color 0.25s ease,
    transform 0.2s ease;
}

.icon-btn:hover {
  background-color: rgba(255, 255, 255, 0.08);
  transform: translateY(-1px);
}

.icon-btn:active {
  transform: scale(0.94);
}


/* =========================================================
   DESKTOP PILL NAV
   ========================================================= */

.nav-pill-container {
  position: relative;
}

@media (min-width: 768px) {

  .nav-pill-container {
    background-color: rgba(255, 255, 255, 0.04);

    border: 1px solid rgba(255, 255, 255, 0.08);

    border-radius: 9999px;

    padding: 0.25rem;
  }
}


/* =========================================================
   ACTIVE PILL INDICATOR
   ========================================================= */

.nav-pill-indicator {
  position: absolute;

  top: 0.25rem;
  bottom: 0.25rem;
  left: 0;

  width: 0;

  border-radius: 9999px;

  background-color:
    var(--color-primary-accent);

  opacity: 0;

  transform: translate3d(0, 0, 0);

  transition:
    transform 0.4s cubic-bezier(0.65, 0, 0.35, 1),
    width 0.4s cubic-bezier(0.65, 0, 0.35, 1),
    opacity 0.2s ease;

  will-change:
    transform,
    width,
    opacity;

  z-index: 0;

  pointer-events: none;
}


/* =========================================================
   DESKTOP NAV LINK
   ========================================================= */

.nav-pill-container li {
  position: relative;
  z-index: 1;
}

.mobile-nav-link {
  display: block;

  text-align: center;

  color: #d4d4d8;

  font-weight: 500;

  padding:
    0.7rem
    1rem;

  border-radius: 9999px;

  background-color: transparent;

  border: 1px solid transparent;

  position: relative;

  transition:
    color 0.25s ease,
    background-color 0.25s ease,
    border-color 0.25s ease,
    transform 0.2s ease;
}

.mobile-nav-link:hover,
.mobile-nav-link:focus-visible {
  color: #fff;

  background-color:
    rgba(255, 255, 255, 0.08);

  border-color:
    rgba(255, 255, 255, 0.18);

  transform: translateY(-1px);
}

.mobile-nav-link:active {
  transform: scale(0.97);
}


/* =========================================================
   ACTIVE DESKTOP LINK
   ========================================================= */

.mobile-nav-link.router-link-exact-active {
  color: #18181b;

  font-weight: 600;
}

@media (min-width: 768px) {

  .mobile-nav-link {
    padding:
      0.55rem
      1.1rem;
  }

  .mobile-nav-link.router-link-exact-active {
    background-color: transparent;
    border-color: transparent;
  }

}


/* =========================================================
   MOBILE DROPDOWN
   ========================================================= */

@media (max-width: 767px) {

  .mobile-dropdown {
    display: none;

    position: absolute;

    top: 100%;
    left: 0;

    width: 100%;

    background-color:
      rgba(18, 18, 18, 0.94);

    backdrop-filter:
      blur(16px);

    -webkit-backdrop-filter:
      blur(16px);

    border-bottom:
      1px solid
      rgba(255, 255, 255, 0.08);

    padding:
      0.75rem
      1.25rem
      1.25rem;
  }

  .mobile-dropdown.mobile-dropdown-open {
    display: block;

    animation:
      dropdownFadeIn
      0.25s
      cubic-bezier(0.22, 1, 0.36, 1)
      both;
  }

  .mobile-dropdown ul {
    width: 100%;
  }

  .mobile-dropdown-list {
    gap: 0.4rem;
  }

  .mobile-dropdown .nav-pill-indicator {
    display: none;
  }

  .mobile-nav-link {
    width: 100%;
  }

  .mobile-nav-link.router-link-exact-active {
    color: #18181b;

    background-color:
      #e4e4e7;

    border-color:
      #e4e4e7;
  }
}

@keyframes dropdownFadeIn {

  from {
    opacity: 0;
    transform: translate3d(0, -8px, 0);
  }

  to {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}


/* =========================================================
   BURGER
   ========================================================= */

.burger-btn {
  display: flex;

  flex-direction: column;

  justify-content: center;

  align-items: center;

  gap: 5px;

  width: 36px;
  height: 36px;

  border: none;

  background: transparent;

  cursor: pointer;

  padding: 0;

  border-radius: 9999px;

  transition:
    background-color 0.25s ease,
    transform 0.2s ease;
}

.burger-btn:hover {
  background-color:
    rgba(255, 255, 255, 0.06);
}

.burger-btn:active {
  transform: scale(0.94);
}

.burger-line {
  display: block;

  width: 22px;

  height: 2px;

  background-color:
    #e4e4e7;

  border-radius: 2px;

  transition:
    transform 0.3s cubic-bezier(0.65, 0, 0.35, 1),
    opacity 0.25s ease;
}

.burger-btn-open
.burger-line:nth-child(1) {
  transform:
    translateY(7px)
    rotate(45deg);
}

.burger-btn-open
.burger-line:nth-child(2) {
  opacity: 0;
}

.burger-btn-open
.burger-line:nth-child(3) {
  transform:
    translateY(-7px)
    rotate(-45deg);
}


/* =========================================================
   MOBILE BOTTOM TAB
   ========================================================= */

footer.gpu-fix,
footer.gpu-fix nav {
  overflow: visible;
}

.mobile-tab-link {
  display: flex;

  flex-direction: column;

  align-items: center;

  gap: 0.35rem;

  padding:
    0.25rem
    0.5rem;

  border-radius: 0.9rem;

  position: relative;

  transition:
    color 0.25s ease,
    transform 0.2s ease;
}

.mobile-tab-link:hover {
  color: #fff;
}

.mobile-tab-link:active {
  transform: scale(0.95);
}

.mobile-tab-icon-circle {
  width: 22px;
  height: 22px;

  display: flex;

  align-items: center;
  justify-content: center;

  border-radius: 9999px;

  color: inherit;

  transition:
    transform 0.45s cubic-bezier(0.34, 1.56, 0.64, 1),
    background-color 0.3s ease,
    box-shadow 0.3s ease,
    color 0.3s ease,
    border-color 0.3s ease;
}

.mobile-tab-icon-circle svg {
  width: 20px;
  height: 20px;

  transition:
    width 0.3s ease,
    height 0.3s ease;
}

.mobile-tab-label {
  transition:
    color 0.25s ease,
    font-weight 0.25s ease,
    transform 0.25s ease;
}


/* ACTIVE MOBILE TAB */

.mobile-tab-link.router-link-exact-active
.mobile-tab-icon-circle {
  transform:
    translateY(-16px)
    scale(1.35);

  background-color:
    #ffffff;

  border:
    3px solid
    #121212;

  box-shadow:
    0 6px 16px
    rgba(0, 0, 0, 0.4);

  color:
    #18181b;
}

.mobile-tab-link.router-link-exact-active
.mobile-tab-icon-circle svg {
  width: 18px;
  height: 18px;
}

.mobile-tab-link.router-link-exact-active
.mobile-tab-label {
  color: #fff;

  font-weight: 700;

  transform:
    translateY(-4px);
}


/* =========================================================
   FOOTER
   ========================================================= */

.simple-footer {
  font-family:
    'Poppins',
    'Inter',
    sans-serif;

  background:
    linear-gradient(
      135deg,
      var(--color-dark-bg-start) 60%,
      var(--color-dark-bg-end) 100%
    );

  border-top-left-radius:
    1.5rem;

  border-top-right-radius:
    1.5rem;

  box-shadow:
    0 -6px 20px
    rgba(255, 255, 255, 0.12);
}

.bg-dark-gradient {
  background:
    linear-gradient(
      120deg,
      var(--color-dark-bg-start) 60%,
      var(--color-dark-bg-end) 100%
    );
}

.footer-title {
  font-size: 1.3rem;

  font-weight: 700;

  letter-spacing: 0.05em;

  color:
    var(--color-primary-accent);

  margin-bottom: 1rem;

  text-shadow:
    0 1px 4px
    rgba(255, 255, 255, 0.3);

  position: relative;
}

.footer-title::after {
  content: '';

  display: block;

  width: 32px;

  height: 2px;

  border-radius: 1px;

  background:
    var(--color-primary-accent);

  margin-top: 0.3rem;
}

.footer-desc {
  color:
    var(--color-text-secondary);

  font-size: 1rem;

  margin-bottom: 1rem;

  line-height: 1.6;

  opacity: 0.9;
}


/* =========================================================
   FOOTER NAVIGATION
   ========================================================= */

.footer-links-grid {
  display: grid;

  grid-template-columns:
    repeat(2, 1fr);

  gap: 0.6rem;
}

.footer-nav-btn {
  display: block;

  text-align: center;

  padding:
    0.5rem
    0.8rem;

  color:
    var(--color-text-base);

  font-weight: 500;

  font-size: 0.95rem;

  border-radius:
    0.5rem;

  background-color:
    var(--color-dark-bg-end);

  border:
    1px solid
    rgba(255, 255, 255, 0.15);

  transition:
    color 0.25s ease,
    background-color 0.25s ease,
    border-color 0.25s ease,
    transform 0.25s ease,
    box-shadow 0.25s ease;
}

.footer-nav-btn:hover {
  color:
    #18181b;

  background-color:
    var(--color-primary-accent);

  border-color:
    var(--color-primary-accent);

  box-shadow:
    0 2px 8px
    rgba(255, 255, 255, 0.35);

  transform:
    translateY(-1px);
}


/* =========================================================
   FOOTER CONTACT
   ========================================================= */

.footer-btn-contact {
  display: inline-block;

  background:
    var(--color-primary-accent);

  color:
    #18181b;

  font-weight: 600;

  border: none;

  border-radius:
    0.5rem;

  padding:
    0.7rem
    1.8rem;

  font-size: 1rem;

  letter-spacing: 0.03em;

  box-shadow:
    0 2px 10px
    rgba(255, 255, 255, 0.35);

  transition:
    background-color 0.3s ease,
    color 0.3s ease,
    transform 0.3s ease,
    box-shadow 0.3s ease;

  text-align: center;
}

.footer-btn-contact:hover {
  background:
    var(--color-secondary-accent);

  color:
    #18181b;

  transform:
    translateY(-1px);

  box-shadow:
    0 4px 15px
    rgba(255, 255, 255, 0.5);
}


/* =========================================================
   FOOTER SOCIAL
   ========================================================= */

.footer-social {
  display: inline-flex;

  align-items: center;

  justify-content: center;

  width: 40px;
  height: 40px;

  border-radius: 50%;

  background-color:
    var(--color-dark-bg-end);

  border:
    1px solid
    var(--color-primary-accent);

  color:
    var(--color-primary-accent);

  transition:
    background-color 0.2s ease,
    color 0.2s ease,
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.footer-social .footer-icon {
  width: 20px;
  height: 20px;
}

.footer-social:hover {
  background-color:
    var(--color-primary-accent);

  color:
    #18181b;

  transform:
    translateY(-2px);

  box-shadow:
    0 2px 10px
    rgba(255, 255, 255, 0.5);
}


/* =========================================================
   FOOTER CONTACT LINK
   ========================================================= */

.footer-contact-link {
  display: flex;

  align-items: center;

  gap: 0.6rem;

  width: fit-content;

  color:
    var(--color-text-secondary);

  transition:
    color 0.25s ease,
    transform 0.25s ease;
}

.footer-contact-link:not(.footer-contact-static):hover {
  color:
    var(--color-primary-accent);

  transform:
    translateX(3px);
}

.footer-contact-icon {
  display: inline-flex;

  align-items: center;

  justify-content: center;

  width: 26px;
  height: 26px;

  border-radius: 50%;

  background-color:
    var(--color-dark-bg-end);

  border:
    1px solid
    rgba(255, 255, 255, 0.12);

  flex-shrink: 0;
}


/* =========================================================
   FOOTER GLOW
   ========================================================= */

.footer-glow {
  position: absolute;

  border-radius: 50%;

  filter: blur(80px);

  pointer-events: none;

  z-index: 0;
}

.footer-glow-1 {
  width: 280px;
  height: 280px;

  top: -80px;
  left: -60px;

  background:
    rgba(212, 212, 216, 0.12);
}

.footer-glow-2 {
  width: 320px;
  height: 320px;

  bottom: -100px;
  right: -80px;

  background:
    rgba(161, 161, 170, 0.1);
}

.simple-footer .max-w-6xl,
.footer-bottom {
  position: relative;
  z-index: 1;
}


/* =========================================================
   FOOTER BOTTOM
   ========================================================= */

.footer-bottom {
  margin-top: 2.5rem;

  padding-top: 1.25rem;

  max-width: 72rem;

  margin-left: auto;
  margin-right: auto;

  padding-left: 1.5rem;
  padding-right: 1.5rem;

  border-top:
    1px solid
    rgba(255, 255, 255, 0.08);

  display: flex;

  align-items: center;

  justify-content: center;

  gap: 1rem;

  font-size: 0.75rem;

  letter-spacing: 0.05em;

  color:
    #6b6b70;
}

.footer-top-btn {
  display: inline-flex;

  align-items: center;

  justify-content: center;

  width: 28px;
  height: 28px;

  border-radius: 50%;

  border:
    1px solid
    rgba(255, 255, 255, 0.15);

  color:
    var(--color-primary-accent);

  transition:
    background-color 0.25s ease,
    color 0.25s ease,
    transform 0.25s ease;
}

.footer-top-btn:hover {
  background-color:
    var(--color-primary-accent);

  color:
    #18181b;

  transform:
    translateY(-3px);
}


/* =========================================================
   REDUCED MOTION
   ========================================================= */

@media (prefers-reduced-motion: reduce) {

  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
  }

  .section {
    opacity: 1;
    transform: none;
    transition: none;
  }

  .brand-typing-text {
    animation: none;

    width: 13ch;

    border-right: none;

    position: static;
  }

  .brand-typing-placeholder {
    display: none;
  }

  .nav-pill-indicator {
    transition: none;
  }

  .mobile-tab-icon-circle {
    transition: none;
  }
}


/* =========================================================
   MOBILE
   ========================================================= */

@media (max-width: 767px) {

  .simple-footer {
    padding-top: 2rem;

    padding-bottom: 1.5rem;

    border-top-left-radius:
      1rem;

    border-top-right-radius:
      1rem;
  }

  .simple-footer .max-w-6xl {
    grid-template-columns: 1fr;

    gap: 2.5rem;
  }

  .footer-links-grid {
    grid-template-columns:
      repeat(3, 1fr);

    gap: 0.5rem;
  }

  .footer-nav-btn {
    font-size: 0.85rem;

    padding:
      0.4rem
      0.6rem;
  }

  .footer-btn-contact {
    display: block;

    width: 100%;

    margin-top: 1rem;
  }

  .footer-bottom {
    flex-direction: column-reverse;

    gap: 0.75rem;

    text-align: center;

    padding-bottom: 4.5rem;
  }
}


/* =========================================================
   SMALL MOBILE
   ========================================================= */

@media (max-width: 480px) {

  .footer-links-grid {
    grid-template-columns:
      repeat(2, 1fr);
  }

}
</style>