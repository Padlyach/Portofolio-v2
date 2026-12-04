
<template>
  <section class="relative max-w-7xl mx-auto px-5 md:px-12 ">
    <!-- Glow background -->
    <div class="pointer-events-none absolute -top-20 left-1/2 -translate-x-1/2 w-[600px] h-[300px] bg-white/5 blur-3xl rounded-full"></div>

    <!-- HEADER -->
    <header class="relative text-center mb-12 md:mb-16 animate-fade-in">
      <!-- Stats -->
      <div class="mt-8 grid grid-cols-2 md:grid-cols-4 gap-3 md:gap-4 max-w-3xl mx-auto">
        <div
          v-for="stat in stats"
          :key="stat.label"
          class="px-4 py-4 bg-zinc-800/60 border border-zinc-700 rounded-xl hover:border-zinc-500 transition-colors"
        >
          <div class="text-2xl md:text-3xl font-bold text-white">
            {{ stat.value }}
          </div>
          <div class="text-xs md:text-sm text-zinc-400 mt-1">
            {{ stat.label }}
          </div>
        </div>
      </div>

      <!-- Filter tahun -->
      <div class="mt-8 flex flex-wrap justify-center gap-2">
        <button
          v-for="y in yearOptions"
          :key="y"
          @click="selectedYear = y"
          :class="[
            'px-4 py-1.5 rounded-full text-sm font-medium border transition-all',
            selectedYear === y
              ? 'bg-white text-zinc-900 border-white'
              : 'bg-zinc-800/60 text-zinc-300 border-zinc-700 hover:border-zinc-400'
          ]"
        >
          {{ y === 'all' ? 'Semua' : y }}
        </button>
      </div>
    </header>

    <!-- LIST SERTIFIKAT -->
    <div class="relative grid grid-cols-1 lg:grid-cols-2 gap-6 md:gap-8">
      <article
        v-for="(certificate, index) in filteredCertificates"
        :key="certificate.id"
        class="group relative flex flex-col bg-zinc-900/80 border border-zinc-800 rounded-2xl overflow-hidden transition-all duration-500 hover:border-zinc-500 hover:shadow-2xl hover:shadow-white/5 hover:-translate-y-1 animate-fade-in-up"
        :style="{ animationDelay: index * 0.1 + 's' }"
      >

        <!-- Gambar -->
        <div :class="['grid gap-1 bg-zinc-950', certificate.image2 ? 'grid-cols-2' : 'grid-cols-1']">
          <button
            v-for="(img, i) in imagesOf(certificate)"
            :key="i"
            type="button"
            @click="openPreview(certificate, i)"
            class="relative overflow-hidden aspect-[4/3] bg-zinc-950 focus:outline-none"
          >
            <img
              v-if="!brokenImages[img]"
              :src="img"
              :alt="certificate.title + ' - ' + (i + 1)"
              loading="lazy"
              @error="markBroken(img)"
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
            />

            <!-- Fallback -->
            <div
              v-else
              class="w-full h-full flex flex-col items-center justify-center gap-2 text-zinc-500 p-4 text-center"
            >
              <svg class="w-10 h-10" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="1.5"
                  d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"
                />
              </svg>

              <span class="text-xs break-all">
                Gambar tidak ditemukan:<br>{{ img }}
              </span>
            </div>

            <!-- Overlay zoom -->
            <div class="absolute inset-0 flex items-center justify-center bg-zinc-950/60 opacity-0 hover:opacity-100 transition-opacity duration-300">
              <span class="flex items-center gap-2 px-3 py-1.5 bg-white text-zinc-900 text-xs font-semibold rounded-lg">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path
                    stroke-linecap="round"
                    stroke-linejoin="round"
                    stroke-width="2"
                    d="M21 21l-4.35-4.35M11 8v6m-3-3h6m5 0a8 8 0 11-16 0 8 8 0 0116 0z"
                  />
                </svg>
                Lihat
              </span>
            </div>
          </button>
        </div>

        <!-- Nomor -->
        <div class="absolute top-3 left-3 z-10 w-10 h-10 bg-zinc-900/90 backdrop-blur rounded-full flex items-center justify-center text-white font-bold border border-zinc-600 shadow-lg">
          {{ certificate.id }}
        </div>

        <!-- Isi -->
        <div class="flex flex-col flex-1 p-5 md:p-6">
          <div class="flex items-start gap-3 mb-3">
            <div class="w-1 self-stretch min-h-[2rem] bg-gradient-to-b from-white to-zinc-600 rounded-full"></div>

            <h2 class="text-lg md:text-xl font-bold text-white leading-snug">
              {{ certificate.title }}
            </h2>
          </div>

          <p class="text-sm text-zinc-400 leading-relaxed">
            {{ certificate.description }}
          </p>

          <!-- Badge -->
          <div class="flex flex-wrap gap-2 mt-auto pt-5">
            <span class="badge">
              <svg class="w-4 h-4 text-zinc-300" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
              Verified
            </span>

            <span class="badge">
              <svg class="w-4 h-4 text-green-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M5 13l4 4L19 7"
                />
              </svg>
              Completed
            </span>

            <span class="badge">
              <svg class="w-4 h-4 text-blue-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z"
                />
              </svg>
              {{ certificate.year }}
            </span>
          </div>
        </div>
      </article>
    </div>

    <!-- Kosong -->
    <p
      v-if="filteredCertificates.length === 0"
      class="text-center text-zinc-500 mt-10"
    >
      Belum ada sertifikat di tahun ini.
    </p>

  </section>

  <!-- ================= MODAL PREVIEW ================= -->
  <!-- Teleport membuat modal berada langsung di dalam body -->
  <Teleport to="body">
    <transition name="fade">
      <div
        v-if="preview"
        @click.self="closePreview"
        class="fixed inset-0 z-[9999] flex items-center justify-center bg-black/90 backdrop-blur-sm p-4"
      >

        <!-- Tombol Tutup -->
        <button
          @click="closePreview"
          aria-label="Tutup"
          class="absolute top-4 right-4 z-50 w-10 h-10 flex items-center justify-center rounded-full bg-zinc-800 text-white hover:bg-zinc-700 transition-colors"
        >
          ✕
        </button>

        <!-- Sebelumnya -->
        <button
          v-if="previewImages.length > 1"
          @click="prevImage"
          aria-label="Sebelumnya"
          class="absolute left-3 md:left-8 z-50 w-10 h-10 flex items-center justify-center rounded-full bg-zinc-800 text-white hover:bg-zinc-700 transition-colors"
        >
          ‹
        </button>

        <!-- Gambar Preview -->
        <figure class="max-w-5xl w-full flex flex-col items-center">
          <img
            :src="previewImages[preview.index]"
            :alt="preview.certificate.title"
            class="max-h-[80vh] max-w-full w-auto mx-auto rounded-xl shadow-2xl object-contain"
          />

          <figcaption class="mt-4 text-center text-zinc-300 text-sm">
            {{ preview.certificate.title }}

            <span
              v-if="previewImages.length > 1"
              class="text-zinc-500"
            >
              ({{ preview.index + 1 }}/{{ previewImages.length }})
            </span>
          </figcaption>
        </figure>

        <!-- Berikutnya -->
        <button
          v-if="previewImages.length > 1"
          @click="nextImage"
          aria-label="Berikutnya"
          class="absolute right-3 md:right-8 z-50 w-10 h-10 flex items-center justify-center rounded-full bg-zinc-800 text-white hover:bg-zinc-700 transition-colors"
        >
          ›
        </button>

      </div>
    </transition>
  </Teleport>
</template>

<script>
export default {
  data() {
    return {
      selectedYear: 'all',
      preview: null,
      brokenImages: {},

      certificates: [
        {
          id: 1,
          year: 2023,
          image1: '/img/wanteknologi1.jpg',
          image2: '/img/wanteknologi2.jpg',
          title: 'Sertifikasi Kompetensi Membuat Landing Page Dengan HTML dan CSS',
          description: 'Penerapan teknik formatting, penerapan teknik layouting, dan penerapan hyperlink.',
        },
        {
          id: 2,
          year: 2024,
          image1: '/img/dimensikreyasi2.jpg',
          image2: '/img/dimensikreyasi.jpg',
          title: 'Sertifikasi Kompetensi Membangun Website Library Management dengan Framework Laravel',
          description: 'Penghargaan atas kontribusi dalam pengembangan sistem Bumdesma dari Kreasi Media. Membangun platform digital untuk mendukung ekonomi desa melalui teknologi informasi.',
        },
        {
          id: 3,
          year: 2024,
          image1: '/img/kreasimedia1.jpg',
          image2: '/img/kreasimedia2.jpg',
          title: 'Sertifikasi Kompetensi Membangun Website Library Management dengan Framework Laravel',
          description: 'Membuat Authentication dengan Library Breeze, Merancang Database dengan MySQL pada Pemrograman Framework Laravel, dan Membuat Interface Website dengan Tailwind CSS.',
        },
        {
          id: 4,
          year: 2025,
          image1: '/img/ginvo1.jpg',
          image2: '/img/ginvo2.jpg',
          title: 'Sertifikasi Kompetensi Membangun Fullstack Mobile App dengan Framework React Native dan Laravel',
          description: 'Frontend: Styling menggunakan TWRNC, Fetching API dari Backend Laravel, Fetching API NewsAPI, dan Fetching API Public. Backend: Membuat RESTful API dengan Laravel, Autentikasi menggunakan Sanctum, dan CRUD Resource API.',
        },
        {
          id: 5,
          year: 2023,
          image1: '/img/zeropelanggaran.jpg',
          title: 'Sertifikat Penghargaan Siswa/Siswi Kategori Zero Pelanggaran',
          description: 'Diberikan atas Pencapaiannya Menjadi Siswa/Siswi dengan Kategori Zero Pelanggaran pada Semester Ganjil Tahun Pelajaran 2024/2025.',
        },
        {
          id: 6,
          year: 2025,
          image1: '/img/bnsp.jpg',
          title: 'Surat Hasil Kompetensi dari BNSP',
          description: 'Diberikan atas hasil pengerjaan BNSP dengan nilai KOMPETEN dan bersertifikat nasional.',
        },
      ],
    }
  },

  computed: {
    latestYear() {
      if (!this.certificates.length) {
        return new Date().getFullYear()
      }

      return Math.max(...this.certificates.map(c => c.year))
    },

    yearOptions() {
      const years = [
        ...new Set(this.certificates.map(c => c.year))
      ].sort((a, b) => b - a)

      return ['all', ...years]
    },

    filteredCertificates() {
      if (this.selectedYear === 'all') {
        return this.certificates
      }

      return this.certificates.filter(
        c => c.year === this.selectedYear
      )
    },

    stats() {
      const text = c =>
        (c.title + ' ' + c.description).toLowerCase()

      return [
        {
          label: 'Total Sertifikat',
          value: this.certificates.length
        },
        {
          label: 'Web Development',
          value: this.certificates.filter(
            c => /html|css|website|laravel/.test(text(c))
          ).length
        },
        {
          label: 'Mobile App',
          value: this.certificates.filter(
            c => /mobile|react native/.test(text(c))
          ).length
        },
        {
          label: 'Tahun Terbaru',
          value: this.latestYear
        },
      ]
    },

    previewImages() {
      return this.preview
        ? this.imagesOf(this.preview.certificate)
        : []
    },
  },

  methods: {
    imagesOf(c) {
      return [c.image1, c.image2].filter(Boolean)
    },

    markBroken(src) {
      this.brokenImages = {
        ...this.brokenImages,
        [src]: true
      }

      console.warn(
        'Gambar tidak ditemukan:',
        src,
        '-> pastikan file ada di folder public/img/'
      )
    },

    // BUKA POPUP
    openPreview(certificate, index) {
      const src = this.imagesOf(certificate)[index]

      if (this.brokenImages[src]) return

      this.preview = {
        certificate,
        index
      }

      // Kunci scroll halaman
      document.body.style.overflow = 'hidden'
    },

    // TUTUP POPUP
    closePreview() {
      this.preview = null

      // Kembalikan scroll halaman
      document.body.style.overflow = ''
    },

    // GAMBAR BERIKUTNYA
    nextImage() {
      if (!this.previewImages.length) return

      this.preview.index =
        (this.preview.index + 1) % this.previewImages.length
    },

    // GAMBAR SEBELUMNYA
    prevImage() {
      const n = this.previewImages.length

      if (!n) return

      this.preview.index =
        (this.preview.index - 1 + n) % n
    },

    // KEYBOARD
    onKey(e) {
      if (!this.preview) return

      if (e.key === 'Escape') {
        this.closePreview()
      }

      if (e.key === 'ArrowRight') {
        this.nextImage()
      }

      if (e.key === 'ArrowLeft') {
        this.prevImage()
      }
    },
  },

  mounted() {
    window.addEventListener('keydown', this.onKey)
  },

  beforeUnmount() {
    window.removeEventListener('keydown', this.onKey)

    // Pastikan scroll kembali normal
    document.body.style.overflow = ''
  },
}
</script>

<style scoped>
@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(20px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 0.8s ease-out both;
}

.animate-fade-in-up {
  animation: fade-in-up 0.6s ease-out both;
}

/* Badge */
.badge {
  display: inline-flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.35rem 0.75rem;
  font-size: 0.75rem;
  color: #d4d4d8;
  background: rgba(39, 39, 42, 0.6);
  border: 1px solid #3f3f46;
  border-radius: 0.5rem;
}

/* Modal animation */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.25s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  .animate-fade-in,
  .animate-fade-in-up {
    animation: none;
  }

  .fade-enter-active,
  .fade-leave-active {
    transition: none;
  }
}
</style>
