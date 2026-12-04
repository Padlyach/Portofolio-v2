<template>
  <section class="max-w-7xl mx-auto px-5 md:px-12 ">
    <!-- ============ HEADER ============ -->
    

    <!-- ============ FILTER (segmented control) ============ -->
    <div class="flex justify-center mb-10">
      <div class="inline-flex p-1 bg-zinc-900 border border-zinc-800 rounded-xl">
        <button
          v-for="f in filters"
          :key="f.value"
          @click="activeFilter = f.value"
          :class="[
            'px-4 md:px-5 py-2 rounded-lg text-sm font-medium transition-colors duration-200',
            activeFilter === f.value ? 'bg-white text-zinc-900' : 'text-zinc-400 hover:text-white'
          ]">
          {{ f.label }}
          <span :class="['ml-1 text-xs', activeFilter === f.value ? 'text-zinc-500' : 'text-zinc-600']">
            {{ f.count }}
          </span>
        </button>
      </div>
    </div>

    <!-- ============ GRID ============ -->
    <!-- :key="activeFilter" -> animasi masuk diputar ulang tiap ganti filter -->
    <div :key="activeFilter" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
      <article
        v-for="(item, index) in filteredItems"
        :key="item.id"
        class="card fade-up group flex flex-col bg-zinc-900 border border-zinc-800 rounded-2xl overflow-hidden"
        :style="{ animationDelay: Math.min(index, 8) * 60 + 'ms' }">

        <!-- Gambar -->
        <div class="relative aspect-video overflow-hidden bg-zinc-950">
          <img
            v-if="!broken[item.id]"
            :src="imageOf(item)"
            :alt="item.name"
            loading="lazy"
            decoding="async"
            width="640" height="360"
            @error="broken = { ...broken, [item.id]: true }"
            class="card-img w-full h-full object-cover" />
          <div v-else class="w-full h-full flex items-center justify-center text-zinc-600 text-xs">
            {{ imageOf(item) }} tidak ditemukan
          </div>

          <span :class="[
            'absolute top-3 left-3 px-2.5 py-1 rounded-md text-[11px] font-semibold',
            item.category === 'frontend' ? 'bg-blue-500 text-white' : 'bg-emerald-500 text-white'
          ]">
            {{ item.category === 'frontend' ? 'Frontend' : 'Full Stack' }}
          </span>
        </div>

        <!-- Isi -->
        <div class="flex flex-col flex-1 p-5">
          <h3 class="text-base font-semibold text-white line-clamp-1">{{ item.name }}</h3>
          <p class="mt-2 text-sm text-zinc-400 leading-relaxed line-clamp-2">{{ item.status }}</p>

          <div class="flex flex-wrap gap-1.5 mt-4">
            <span
              v-for="tech in techList(item)"
              :key="tech"
              class="px-2 py-0.5 text-[11px] text-zinc-300 bg-zinc-800 rounded-md">
              {{ tech }}
            </span>
          </div>

          <!-- Link -->
          <div class="flex gap-2 mt-auto pt-5">
            <a v-if="item.github" :href="item.github" target="_blank" rel="noopener noreferrer"
               class="btn bg-zinc-800 text-white hover:bg-zinc-700">
              <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"/></svg>
              Code
            </a>
            <a v-if="item.demo" :href="item.demo" target="_blank" rel="noopener noreferrer"
               class="btn bg-white text-zinc-900 hover:bg-zinc-200">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
              Demo
            </a>
            <span v-if="!item.github && !item.demo" class="text-xs text-zinc-600 py-2">
              🔒 Private project
            </span>
          </div>
        </div>
      </article>
    </div>

    <p v-if="filteredItems.length === 0" class="text-center text-zinc-500 py-16">
      Tidak ada project dalam kategori ini
    </p>
  </section>
</template>

<script>
export default {
  data() {
    return {
      activeFilter: 'all',
      broken: {},
      items: [
        { id: 1, name: 'Website Creative Design', imageUrl: 'creative', category: 'frontend',
          status: 'Project Awal Mulai Belajar HTML dan CSS, Di Pelajari Saat Semester 1 Kelas X Dengan Dampingan Guru.',
          tech: 'HTML, CSS', github: '', demo: '' },
        { id: 2, name: 'Website Fodie', imageUrl: 'fodie', category: 'frontend',
          status: 'Website Makanan Terbaik, Dengan Tampilan Desain Perpaduan Warna Orange Dan Putih Yang Cocok Untuk Resto.',
          tech: 'HTML, Tailwind CSS', github: '', demo: '' },
        { id: 3, name: 'Website Travel Indonesia', imageUrl: 'travelindo', category: 'fullstack',
          status: 'Website Travel Sepulau Jawa Yang Menampilkan Tempat Wisata Atau Penginapan Terbaik, Dengan Deskripsi Jelas.',
          tech: 'Laravel 9, Bootstrap', github: '', demo: '' },
        { id: 4, name: 'Website BNSP Hotel', imageUrl: 'bnsphotel', category: 'fullstack',
          status: 'Website Hotel Yang di buat responsif menggunakan framwork Laravel serta database Mysql.',
          tech: 'Laravel 12, Tailwind CSS, JS, PHP, MySQL', github: '', demo: '' },
        { id: 5, name: 'Website Perpustakaan Online', imageUrl: 'perpustakaan', category: 'fullstack',
          status: 'Website Perpustakaan Online, Yang Dapat Menyimpan Data Meminjam Dan Mengembalikan Buku Dengan Sistem CRUD.',
          tech: 'Laravel, PHP, Tailwind, MySQL', github: '', demo: '' },
        { id: 6, name: 'Website Beasiswa', imageUrl: 'beasiswa', category: 'fullstack',
          status: 'Website landing page untuk promosi kedai kopi lokal, desain minimalis dan modern dengan animasi smooth.',
          tech: 'Laravel 12, Tailwind CSS, PHP, MySQL', github: 'https://github.com/Padlyach/JWD-BEASISWA', demo: '' },
        { id: 7, name: 'Website Hotel Palem', imageUrl: 'hotelpalem', category: 'fullstack',
          status: 'Versi pertama portfolio pribadi dengan HTML dan CSS dasar. Project pembelajaran fundamental web development.',
          tech: 'Laravel 12, Tailwind CSS, JS, PHP, MySQL', github: 'https://github.com/Padlyach/JWD-HOTELAN', demo: '' },
        { id: 8, name: 'Website Library', imageUrl: 'library', category: 'fullstack',
          status: 'Website toko online sederhana dengan fitur cart, checkout, payment gateway, dan admin dashboard lengkap.',
          tech: 'Laravel 12, Tailwind CSS, JS, PHP, MySQL', github: '', demo: '' },
        { id: 9, name: 'Website PPDB SMK Pesat', imageUrl: 'ppdbsmkpesat', category: 'fullstack',
          status: 'Dashboard admin responsif untuk mengelola produk, user, dan transaksi dengan charts dan analytics.',
          tech: 'Laravel 12, Tailwind CSS, JS, PHP, MySQL', github: 'https://github.com/Padlyach/PPDB_FE', demo: '' },
        { id: 10, name: 'LSP STP Bogor', imageUrl: 'stpbogor', category: 'fullstack',
          status: 'Ini Adalah Website Sekolah Pariwisata Bogor.',
          tech: 'Laravel 12, Tailwind CSS, JS, PHP, MySQL', github: '', demo: '' },
        { id: 11, name: 'Website Music', imageUrl: 'websitemusic', category: 'frontend',
          status: 'Ini Adalah Website Music Dummy.',
          tech: 'Vue, Tailwind CSS, JS', github: 'https://github.com/Padlyach/WebsiteMusic', demo: 'https://website-music-tau.vercel.app/' },
        { id: 12, name: 'Company Profile SIMBIKA', imageUrl: 'simbika', category: 'frontend',
          status: 'Ini Adalah Website Company Profile Dari Perusahaan Simbika.',
          tech: 'NextJS, Tailwind CSS, JS', github: '', demo: '' },
        { id: 13, name: 'Company Profile SAS', imageUrl: 'sas', category: 'frontend',
          status: 'Ini Adalah Website Company Profile Dari Perusahaan SAS.',
          tech: 'NextJS, Tailwind CSS, JS', github: '', demo: '' },
      ],
    }
  },

  computed: {
    frontendCount() {
      return this.items.filter(i => i.category === 'frontend').length
    },
    fullstackCount() {
      return this.items.filter(i => i.category === 'fullstack').length
    },
    filters() {
      return [
        { value: 'all', label: 'Semua', count: this.items.length },
        { value: 'frontend', label: 'Frontend', count: this.frontendCount },
        { value: 'fullstack', label: 'Full Stack', count: this.fullstackCount },
      ]
    },
    filteredItems() {
      if (this.activeFilter === 'all') return this.items
      return this.items.filter(i => i.category === this.activeFilter)
    },
  },

  methods: {
    imageOf(item) {
      return '/img/portfolio-' + item.imageUrl + '.png'
    },
    techList(item) {
      return item.tech.split(',').map(t => t.trim()).filter(Boolean)
    },
  },
}
</script>

<style scoped>
/* Animasi masuk ringan: cuma opacity + transform (diproses GPU) */
@keyframes fade-up {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: none; }
}
.fade-up { animation: fade-up 0.45s ease-out both; }

/* Hover kartu: naik sedikit + border terang. Tanpa blur & shadow besar biar gak berat */
.card {
  transition: transform 0.25s ease, border-color 0.25s ease;
}
.card:hover {
  transform: translateY(-4px);
  border-color: #52525b; /* zinc-600 */
}
.card-img {
  transition: transform 0.4s ease;
}
.card:hover .card-img {
  transform: scale(1.04);
}

.btn {
  flex: 1;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.4rem;
  padding: 0.55rem 0.75rem;
  border-radius: 0.5rem;
  font-size: 0.8rem;
  font-weight: 600;
  transition: background-color 0.2s ease;
}

.line-clamp-1, .line-clamp-2 {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
.line-clamp-1 { -webkit-line-clamp: 1; }
.line-clamp-2 { -webkit-line-clamp: 2; }

@media (prefers-reduced-motion: reduce) {
  .fade-up { animation: none; }
  .card, .card-img { transition: none; }
}
</style>