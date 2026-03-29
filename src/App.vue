<script setup lang="ts">
import { ref, onMounted, onUnmounted, watch, nextTick } from 'vue'

interface Anime {
  favorites: any;
  mal_id: number;
  title: string;
  images: { webp: { image_url: string; large_image_url: string; } };
  synopsis: string;
  score: number;
  year: number;
  type: string;
  status: string;
  episodes: number;
  genres: { name: string }[];
  popularity?: number;
  members?: number;
  rank?: number;
}

interface GenreStats {
  name: string;
  count: number;
  asciiBar: string;
}

interface LogEntry {
  id: number;
  text: string;
  displayedText: string;
}

const animes = ref<Anime[]>([])
const isLoading = ref<boolean>(false)
const searchQuery = ref<string>('')
const isModalOpen = ref<boolean>(false)
const selectedAnime = ref<Anime | null>(null)

const filterGenre = ref<string>('')
const filterType = ref<string>('')
const filterStatus = ref<string>('')
const orderBy = ref<string>('')

const currentPage = ref<number>(1)
const lastPage = ref<number>(1)
const hasNextPage = ref<boolean>(false)

const activeMenu = ref<string>('DISCOVER')

const randomAnime = ref<Anime | null>(null)
const isScanning = ref<boolean>(false)

const genreStats = ref<GenreStats[]>([])
const isSystemLoading = ref<boolean>(false)

const systemLogs = ref<LogEntry[]>([])
let logIdCounter = 0
const isCRTMode = ref<boolean>(false)

const addLog = (message: string) => {
  const timestamp = new Date().toLocaleTimeString('en-US', { hour12: false, hour: '2-digit', minute: '2-digit', second: '2-digit' })
  const fullText = `[${timestamp}] ${message}`
  
  if (systemLogs.value.length > 15) systemLogs.value.shift() 
  
  const newLog: LogEntry = { id: logIdCounter++, text: fullText, displayedText: '' }
  systemLogs.value.push(newLog)
  
  let charIndex = 0
  const typeInterval = setInterval(() => {
    if (charIndex < fullText.length) {
      newLog.displayedText += fullText.charAt(charIndex)
      charIndex++
    } else {
      clearInterval(typeInterval)
    }
  }, 10) 
}

const isAudioEnabled = ref<boolean>(true)
let audioCtx: AudioContext | null = null

const initAudio = () => {
  if (!audioCtx) audioCtx = new (window.AudioContext || (window as any).webkitAudioContext)()
  if (audioCtx.state === 'suspended') audioCtx.resume()
}

const playSound = (type: 'hover' | 'click' | 'power' | 'typing') => {
  if (!isAudioEnabled.value) return
  initAudio()
  if (!audioCtx) return

  const osc = audioCtx.createOscillator()
  const gain = audioCtx.createGain()
  osc.connect(gain)
  gain.connect(audioCtx.destination)
  const now = audioCtx.currentTime

  if (type === 'hover') {
    osc.type = 'sine'
    osc.frequency.setValueAtTime(800, now)
    osc.frequency.exponentialRampToValueAtTime(1200, now + 0.03)
    gain.gain.setValueAtTime(0.02, now) 
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.03)
    osc.start(now)
    osc.stop(now + 0.03)
  } else if (type === 'click') {
    osc.type = 'square'
    osc.frequency.setValueAtTime(150, now)
    osc.frequency.exponentialRampToValueAtTime(50, now + 0.1)
    gain.gain.setValueAtTime(0.1, now)
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.1)
    osc.start(now)
    osc.stop(now + 0.1)
  } else if (type === 'power') {
    osc.type = 'sawtooth'
    osc.frequency.setValueAtTime(50, now)
    osc.frequency.linearRampToValueAtTime(200, now + 0.4)
    gain.gain.setValueAtTime(0.15, now)
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.4)
    osc.start(now)
    osc.stop(now + 0.4)
  } else if (type === 'typing') {
    osc.type = 'triangle'
    osc.frequency.setValueAtTime(600, now)
    gain.gain.setValueAtTime(0.03, now)
    gain.gain.exponentialRampToValueAtTime(0.001, now + 0.05)
    osc.start(now)
    osc.stop(now + 0.05)
  }
}

const handleInteraction = (action: Function, soundType: 'click' | 'power' = 'click') => {
  playSound(soundType)
  action()
}

// === FITUR 1: THE MATRIX DECRYPT EFFECT ===
// State untuk menyimpan teks yang sedang "didekripsi" pada setiap ID anime
const decryptedTitles = ref<{ [key: number]: string }>({})

// Fungsi untuk memulai animasi cipher/decrypt pada teks
const startDecryptEffect = (animeId: number, originalTitle: string) => {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789@#$%&*<>'
  let iteration = 0
  const maxIterations = 15 // Berapa kali teks mengacak sebelum benar
  
  const interval = setInterval(() => {
    decryptedTitles.value[animeId] = originalTitle
      .split('')
      .map((char, index) => {
        // Jika belum saatnya huruf ini "benar", berikan huruf acak
        if (index < iteration) {
          return originalTitle[index]
        }
        return chars[Math.floor(Math.random() * chars.length)]
      })
      .join('')
    
    // Setiap beberapa langkah, biarkan satu huruf lagi "benar"
    if (iteration >= originalTitle.length) {
      clearInterval(interval)
      decryptedTitles.value[animeId] = originalTitle // Pastikan teks kembali sempurna
    }
    
    iteration += 1 / 2 // Kecepatan efek decrypt
  }, 30)
}
// ==========================================

const isCommandPaletteOpen = ref<boolean>(false)
const commandInput = ref<string>('')
const commandInputRef = ref<HTMLInputElement | null>(null)

const executeCommand = () => {
  const cmd = commandInput.value.trim().toLowerCase()
  commandInput.value = ''
  isCommandPaletteOpen.value = false
  playSound('power')
  addLog(`[CLI_EXEC] > ${cmd}`)

  if (cmd === 'go discover') activeMenu.value = 'DISCOVER'
  else if (cmd === 'go radar') activeMenu.value = 'RADAR_SCAN'
  else if (cmd === 'go system') activeMenu.value = 'SYSTEM'
  else if (cmd.startsWith('search ')) {
    activeMenu.value = 'DISCOVER'
    searchQuery.value = cmd.replace('search ', '')
    applyFilters()
  }
  else if (cmd === 'crt on') isCRTMode.value = true
  else if (cmd === 'crt off') isCRTMode.value = false
  else if (cmd === 'audio on') isAudioEnabled.value = true
  else if (cmd === 'audio off') isAudioEnabled.value = false
  else addLog(`[CLI_ERROR] COMMAND_NOT_RECOGNIZED`)
}

const handleGlobalKeydown = (e: KeyboardEvent) => {
  if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === 'k') {
    e.preventDefault() 
    isCommandPaletteOpen.value = !isCommandPaletteOpen.value
    if (isCommandPaletteOpen.value) {
      playSound('hover')
      nextTick(() => commandInputRef.value?.focus())
    }
  }
  if (e.key === 'Escape' && isCommandPaletteOpen.value) {
    isCommandPaletteOpen.value = false
  }
}

const fetchAnime = async (query: string = '', page: number = 1) => {
  isLoading.value = true
  const hasFilters = query || filterType.value || filterStatus.value || orderBy.value || filterGenre.value
  addLog(hasFilters 
    ? `[EXEC_QUERY] Q:"${query}" GEN:"${filterGenre.value||'ALL'}" TYP:"${filterType.value||'ALL'}" SRT:"${orderBy.value||'DEF'}" PG:${page}` 
    : `[FETCH_TOP] PAGE: ${page}`)
  
  animes.value = [] 
  try {
    let url = ''
    if (!hasFilters) {
      url = `https://api.jikan.moe/v4/top/anime?page=${page}&sfw=true`
    } else {
      const params = new URLSearchParams({ page: page.toString(), sfw: 'true' })
      if (query) params.append('q', query)
      if (filterGenre.value) params.append('genres', filterGenre.value)
      if (filterType.value) params.append('type', filterType.value)
      if (filterStatus.value) params.append('status', filterStatus.value)
      if (orderBy.value) {
        params.append('order_by', orderBy.value)
        params.append('sort', 'desc') 
      }
      url = `https://api.jikan.moe/v4/anime?${params.toString()}`
    }
    
    const response = await fetch(url)
    const result = await response.json()
    animes.value = result.data.slice(0, 16)
    
    // Picu efek Decrypt pada semua judul yang baru di-fetch
    animes.value.forEach(anime => {
      startDecryptEffect(anime.mal_id, anime.title)
    })

    currentPage.value = result.pagination?.current_page || 1
    lastPage.value = result.pagination?.last_visible_page || 1
    hasNextPage.value = result.pagination?.has_next_page || false
    addLog(`[FETCH_SUCCESS] ${animes.value.length} RECORDS RETRIEVED`)
  } catch (error) {
    addLog(`[ERROR] CONNECTION_FAILED`)
  } finally {
    isLoading.value = false
  }
}

const applyFilters = () => {
  currentPage.value = 1
  fetchAnime(searchQuery.value, 1)
}

const resetFilters = () => {
  searchQuery.value = ''
  filterGenre.value = ''
  filterType.value = ''
  filterStatus.value = ''
  orderBy.value = ''
  addLog(`[SYS_CFG] FILTERS_RESET_TO_DEFAULT`)
  applyFilters()
}

const fetchRandomAnime = async () => {
  isScanning.value = true
  randomAnime.value = null 
  addLog(`[RADAR_INIT] SCANNING DATABASE...`)
  try {
    const response = await fetch('https://api.jikan.moe/v4/random/anime?sfw=true')
    const result = await response.json()
    randomAnime.value = result.data
    addLog(`[RADAR_SUCCESS] TARGET ACQUIRED: ID ${result.data.mal_id}`)
  } catch (error) {
    addLog(`[RADAR_ERROR] SCAN_FAILED`)
  } finally {
    setTimeout(() => isScanning.value = false, 800)
  }
}

const fetchSystemData = async () => {
  if (genreStats.value.length > 0) return; 
  isSystemLoading.value = true
  addLog(`[SYS_DATA] ANALYZING GENRE DISTRIBUTION...`)
  try {
    const response = await fetch('https://api.jikan.moe/v4/genres/anime')
    const result = await response.json()
    const sortedGenres = result.data.sort((a: any, b: any) => b.count - a.count).slice(0, 10)
    const maxCount = sortedGenres[0].count
    genreStats.value = sortedGenres.map((genre: any) => ({
      name: genre.name.toUpperCase(),
      count: genre.count,
      asciiBar: '█'.repeat(Math.round((genre.count / maxCount) * 40)) || '▏' 
    }))
    addLog(`[SYS_DATA] ANALYSIS COMPLETE`)
  } catch (error) {
    addLog(`[SYS_ERROR] ANALYSIS FAILED`)
  } finally {
    isSystemLoading.value = false
  }
}

const nextPage = () => {
  if (hasNextPage.value) {
    fetchAnime(searchQuery.value, currentPage.value + 1)
    window.scrollTo({ top: 0, behavior: 'auto' })
  }
}

const prevPage = () => {
  if (currentPage.value > 1) {
    fetchAnime(searchQuery.value, currentPage.value - 1)
    window.scrollTo({ top: 0, behavior: 'auto' })
  }
}

// === FITUR 3: SVG RADAR CHART LOGIC ===
// Fungsi matematika untuk menghitung koordinat titik (x, y) dari nilai radar
const getRadarCoordinates = (anime: Anime) => {
  // Nilai dummy (karena API Jikan max score 10, kita normalisasi ke 100)
  const stats = [
    (anime.score || 0) * 10, // Score -> 100 max
    anime.popularity ? Math.min(100, Math.max(20, 100 - (anime.popularity / 100))) : 50, // Kebalikan dari ranking
    anime.members ? Math.min(100, (anime.members / 1000000) * 100) : 40, // Base on popularity
    anime.episodes ? Math.min(100, (anime.episodes / 100) * 100) : 30, // Max 100 eps as benchmark
    (anime.favorites ? Math.min(100, (anime.favorites / 50000) * 100) : (anime.score || 5) * 8) // Asumsi favorit
  ]

  const size = 150 // Ukuran radius SVG
  const center = size / 2

  // Menghitung koordinat sudut dari setiap nilai di jaring laba-laba (Pentagon = 5 sisi)
  return stats.map((val, i) => {
    const angle = (Math.PI * 2 * i) / stats.length - Math.PI / 2
    const radius = (val / 100) * (size / 2.5) // Skala ke dalam box
    return `${center + radius * Math.cos(angle)},${center + radius * Math.sin(angle)}`
  }).join(' ')
}
// ======================================

const openModal = (anime: Anime) => {
  selectedAnime.value = anime
  isModalOpen.value = true
  addLog(`[UI_EVENT] OPEN_REPORT ID: ${anime.mal_id}`)
}

const closeModal = () => {
  isModalOpen.value = false
  setTimeout(() => selectedAnime.value = null, 300)
  addLog(`[UI_EVENT] CLOSE_REPORT`)
}

watch(activeMenu, (newMenu) => {
  addLog(`[UI_NAV] SWITCH_MODULE -> ${newMenu}`)
  if (newMenu === 'SYSTEM') fetchSystemData()
})

watch(isModalOpen, (newValue) => {
  if (newValue) document.body.style.overflow = 'hidden'
  else document.body.style.overflow = ''
})

onMounted(() => {
  window.addEventListener('keydown', handleGlobalKeydown)
  addLog('[SYS_INIT] KERNEL BOOT SUCCESS...')
  setTimeout(() => addLog('[SYS_INIT] ESTABLISHING CONNECTION TO JIKAN API...'), 400)
  fetchAnime()
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleGlobalKeydown)
})
</script>

<template>
  <div :class="isCRTMode ? 'crt-mode' : ''" class="min-h-screen bg-black text-white p-4 md:p-8 md:pl-28 relative selection:bg-neutral-800 transition-all duration-700">
    
    <aside class="hidden md:flex fixed left-6 top-1/2 transform -translate-y-1/2 flex-col items-center justify-between border border-neutral-800 bg-black/90 backdrop-blur-md z-40 py-6 w-12 h-[75vh] shadow-[4px_4px_0px_0px_rgba(255,255,255,0.05)]">
      <div class="text-neutral-500 font-mono text-lg cursor-crosshair hover:text-white transition-colors" @mouseenter="playSound('hover')">⌖</div>
      <nav class="flex flex-col gap-8 items-center">
        <button @click="handleInteraction(() => activeMenu = 'DISCOVER')" @mouseenter="playSound('hover')" class="writing-vertical text-xs font-mono tracking-[0.3em] uppercase py-4 transition-all duration-300 border-l-2" :class="activeMenu === 'DISCOVER' ? 'text-black bg-white border-white shadow-[0_0_10px_rgba(255,255,255,0.5)]' : 'text-neutral-500 border-transparent hover:text-white'">Discover</button>
        <button @click="handleInteraction(() => activeMenu = 'RADAR_SCAN')" @mouseenter="playSound('hover')" class="writing-vertical text-xs font-mono tracking-[0.3em] uppercase py-4 transition-all duration-300 border-l-2" :class="activeMenu === 'RADAR_SCAN' ? 'text-black bg-white border-white shadow-[0_0_10px_rgba(255,255,255,0.5)]' : 'text-neutral-500 border-transparent hover:text-white'">Radar_Scan</button>
        <button @click="handleInteraction(() => activeMenu = 'SYSTEM')" @mouseenter="playSound('hover')" class="writing-vertical text-xs font-mono tracking-[0.3em] uppercase py-4 transition-all duration-300 border-l-2" :class="activeMenu === 'SYSTEM' ? 'text-black bg-white border-white shadow-[0_0_10px_rgba(255,255,255,0.5)]' : 'text-neutral-500 border-transparent hover:text-white'">System</button>
      </nav>
      <div class="text-neutral-700 font-mono text-[9px] writing-vertical tracking-widest cursor-default">SYS.v4.0</div>
    </aside>

    <header class="mb-12 border-b border-neutral-800 pb-8 flex flex-col md:flex-row justify-between items-start md:items-end gap-6">
      <div class="flex items-start gap-4">
        <span class="writing-vertical text-xs text-neutral-600 font-mono tracking-widest pt-2">JIKAN / ARCHIVE v4</span>
        <h1 class="text-6xl md:text-7xl font-black leading-none tracking-tighter text-white typography-outfit crt-flicker">
          A / H<br>
          <span class="text-xs font-light text-neutral-400 tracking-[0.6em] uppercase">Anime Hub</span>
        </h1>
      </div>

      <div class="flex flex-col items-end gap-4 w-full md:w-auto">
        <div class="flex gap-2 items-center">
          <span class="text-[9px] font-mono text-neutral-600 mr-4 hidden md:block">CMD: CTRL + K</span>
          <button @click="handleInteraction(() => isAudioEnabled = !isAudioEnabled)" @mouseenter="playSound('hover')" class="font-mono text-[10px] tracking-widest border border-neutral-700 px-3 py-1 hover:bg-white hover:text-black transition-colors" :class="isAudioEnabled ? 'bg-white text-black' : 'text-neutral-500'">
            AUDIO : {{ isAudioEnabled ? 'ON' : 'OFF' }}
          </button>
          <button @click="handleInteraction(() => isCRTMode = !isCRTMode, 'power')" @mouseenter="playSound('hover')" class="font-mono text-[10px] tracking-widest border border-neutral-700 px-3 py-1 hover:bg-white hover:text-black transition-colors" :class="isCRTMode ? 'bg-white text-black' : 'text-neutral-500'">
            CRT_MODE : {{ isCRTMode ? 'ON' : 'OFF' }}
          </button>
        </div>

        <div class="w-full md:w-80 flex gap-0 border-b border-neutral-700 focus-within:border-white transition-colors duration-300" :class="activeMenu !== 'DISCOVER' ? 'opacity-30 pointer-events-none' : ''">
          <input v-model="searchQuery" @keyup.enter="handleInteraction(applyFilters)" @focus="playSound('hover')" type="text" placeholder="Search Query..." class="w-full px-1 py-3 bg-transparent text-white placeholder:text-neutral-700 focus:outline-none text-sm font-semibold tracking-wide">
          <button @click="handleInteraction(applyFilters)" @mouseenter="playSound('hover')" class="px-3 py-3 text-neutral-600 hover:text-white transition-colors">→</button>
        </div>
      </div>
    </header>

    <div class="border border-neutral-800 relative min-h-[60vh]">
      <div class="absolute -top-3 left-4 bg-black px-2 text-[10px] font-mono tracking-widest text-neutral-500 border border-neutral-800 uppercase z-10">
        ACTIVE_MODULE // {{ activeMenu }}
      </div>

      <div v-show="activeMenu === 'DISCOVER'">
        <div class="border-b border-neutral-800 bg-neutral-900/30 p-4 flex flex-wrap gap-4 items-center font-mono text-xs">
          <span class="text-neutral-500 tracking-widest uppercase mr-2">[ CFG_FILTERS ]</span>
          
          <select v-model="filterGenre" @change="handleInteraction(applyFilters)" @mouseenter="playSound('hover')" class="bg-black border border-neutral-700 text-neutral-300 px-3 py-1.5 outline-none focus:border-white focus:text-white cursor-pointer transition-colors appearance-none text-center">
            <option value="">GENRE: ALL</option>
            <option value="1">GENRE: ACTION</option>
            <option value="2">GENRE: ADVENTURE</option>
            <option value="4">GENRE: COMEDY</option>
            <option value="8">GENRE: DRAMA</option>
            <option value="10">GENRE: FANTASY</option>
            <option value="14">GENRE: HORROR</option>
            <option value="22">GENRE: ROMANCE</option>
            <option value="24">GENRE: SCI-FI</option>
            <option value="36">GENRE: SLICE OF LIFE</option>
            <option value="30">GENRE: SPORTS</option>
          </select>

          <select v-model="filterType" @change="handleInteraction(applyFilters)" @mouseenter="playSound('hover')" class="bg-black border border-neutral-700 text-neutral-300 px-3 py-1.5 outline-none focus:border-white focus:text-white cursor-pointer transition-colors appearance-none text-center">
            <option value="">TYPE: ALL</option>
            <option value="tv">TYPE: TV</option>
            <option value="movie">TYPE: MOVIE</option>
            <option value="ova">TYPE: OVA</option>
          </select>
          <select v-model="filterStatus" @change="handleInteraction(applyFilters)" @mouseenter="playSound('hover')" class="bg-black border border-neutral-700 text-neutral-300 px-3 py-1.5 outline-none focus:border-white focus:text-white cursor-pointer transition-colors appearance-none text-center">
            <option value="">STATUS: ALL</option>
            <option value="airing">STATUS: AIRING</option>
            <option value="complete">STATUS: COMPLETED</option>
            <option value="upcoming">STATUS: UPCOMING</option>
          </select>
          <select v-model="orderBy" @change="handleInteraction(applyFilters)" @mouseenter="playSound('hover')" class="bg-black border border-neutral-700 text-neutral-300 px-3 py-1.5 outline-none focus:border-white focus:text-white cursor-pointer transition-colors appearance-none text-center">
            <option value="">SORT: DEFAULT</option>
            <option value="score">SORT: HIGHEST SCORE</option>
            <option value="popularity">SORT: MOST POPULAR</option>
            <option value="favorites">SORT: MOST FAVORITED</option>
          </select>
          <button @click="handleInteraction(resetFilters)" @mouseenter="playSound('hover')" class="ml-auto text-neutral-500 hover:text-white transition-colors border-b border-transparent hover:border-white pb-0.5">
            [ RESET_ALL ]
          </button>
        </div>

        <div v-if="isLoading" class="flex justify-center items-center h-[50vh]">
          <div class="animate-pulse font-mono text-xs tracking-widest text-neutral-600">SYSTEM // REQUESTING_DATA...</div>
        </div>

        <div v-else>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 xl:grid-cols-4">
            <div 
              v-for="anime in animes" :key="anime.mal_id" 
              @mouseenter="playSound('hover'); startDecryptEffect(anime.mal_id, anime.title)" 
              class="bg-black border-b border-r border-neutral-800 hover:border-neutral-500 transition-all duration-300 group flex flex-col relative"
            >
              <div class="relative w-full aspect-square overflow-hidden bg-neutral-900 border-b border-neutral-800">
                <img :src="anime.images.webp.image_url" :alt="anime.title" class="w-full h-full object-cover filter grayscale group-hover:grayscale-0 group-hover:scale-105 transition-all duration-700">
                <div class="absolute top-0 right-0 bg-white text-black writing-vertical text-[9px] font-bold px-2 py-4 tracking-widest">SCORE // {{ anime.score || 'N/A' }}</div>
              </div>
              <div class="p-6 flex flex-col grow">
                <div class="mb-4">
                  <h2 class="typography-outfit text-xl font-bold leading-tight line-clamp-2 text-white group-hover:text-green-400 transition-colors">
                    {{ decryptedTitles[anime.mal_id] || anime.title }}
                  </h2>
                  <span class="typography-outfit text-xs text-neutral-500 font-light uppercase tracking-widest mt-1.5 block">{{ anime.year || 'N/A' }} // {{ anime.type || 'N/A' }}</span>
                </div>
                <button @click="handleInteraction(() => openModal(anime))" class="mt-auto w-full py-2.5 border border-neutral-700 hover:border-white text-white hover:bg-white hover:text-black text-xs font-semibold rounded-none transition-all duration-300 uppercase tracking-wider">Request Detail</button>
              </div>
            </div>
          </div>
          <div v-if="animes.length === 0" class="text-center py-20 font-mono text-xs tracking-widest text-neutral-700">RESULT // NO_DATA_FOUND</div>
          <div v-if="animes.length > 0" class="flex flex-col sm:flex-row justify-between items-center border-t border-neutral-800 bg-black p-4 gap-4">
            <button @click="handleInteraction(prevPage)" @mouseenter="playSound('hover')" :disabled="currentPage === 1" class="px-6 py-3 border border-neutral-700 hover:border-white text-white hover:bg-white hover:text-black disabled:opacity-20 disabled:pointer-events-none transition-all font-mono text-xs tracking-widest uppercase w-full sm:w-auto">[ &lt;- Prev ]</button>
            <div class="font-mono text-[10px] md:text-xs tracking-[0.2em] text-neutral-500 uppercase">
              <span class="text-white font-bold">PAGE // {{ currentPage }}</span> <span v-if="lastPage > 1" class="text-neutral-700 mx-2">|</span> <span v-if="lastPage > 1">TOTAL // {{ lastPage }}</span>
            </div>
            <button @click="handleInteraction(nextPage)" @mouseenter="playSound('hover')" :disabled="!hasNextPage" class="px-6 py-3 border border-neutral-700 hover:border-white text-white hover:bg-white hover:text-black disabled:opacity-20 disabled:pointer-events-none transition-all font-mono text-xs tracking-widest uppercase w-full sm:w-auto">[ Next -&gt; ]</button>
          </div>
        </div>
      </div>

      <div v-show="activeMenu === 'RADAR_SCAN'" class="flex flex-col items-center justify-center min-h-[60vh] p-8">
        <button @click="handleInteraction(fetchRandomAnime, 'power')" @mouseenter="playSound('hover')" :disabled="isScanning" class="group relative px-12 py-6 border-2 border-neutral-700 hover:border-white bg-black hover:bg-white text-neutral-400 hover:text-black transition-all duration-300 disabled:opacity-50 disabled:pointer-events-none mb-12">
          <div class="absolute inset-0 border border-neutral-800 group-hover:border-black m-1"></div>
          <span class="relative font-mono text-xl tracking-[0.3em] font-bold uppercase">{{ isScanning ? 'SCANNING_DATABASE...' : 'INITIATE_RADAR_SCAN' }}</span>
        </button>
        <Transition name="brutalist-slide">
          <div v-if="randomAnime && !isScanning" class="w-full max-w-4xl border border-neutral-700 bg-neutral-950 flex flex-col md:flex-row">
            <div class="w-full md:w-1/3 relative border-b md:border-b-0 md:border-r border-neutral-700">
              <img :src="randomAnime.images.webp.large_image_url" :alt="randomAnime.title" class="w-full h-full object-cover aspect-[3/4] filter grayscale hover:grayscale-0 transition-all duration-500">
              <div class="absolute top-0 right-0 bg-white text-black writing-vertical text-[10px] font-bold px-2 py-4 tracking-widest">ID // {{ randomAnime.mal_id }}</div>
            </div>
            <div class="w-full md:w-2/3 p-8 md:p-10 flex flex-col justify-between">
              <div>
                <span class="text-sm typography-outfit text-neutral-500 font-light uppercase tracking-[0.4em] mb-2 block">TARGET_ACQUIRED</span>
                <h2 class="typography-outfit text-3xl md:text-4xl font-black leading-tight text-white mb-6">{{ randomAnime.title }}</h2>
                <div class="grid grid-cols-2 gap-4 font-mono text-xs text-neutral-400 mb-6 border-y border-neutral-800 py-4">
                  <div><span class="text-neutral-600">TYPE //</span> <span class="text-white">{{ randomAnime.type || 'N/A' }}</span></div>
                  <div><span class="text-neutral-600">SCORE //</span> <span class="text-white">{{ randomAnime.score || 'N/A' }}</span></div>
                  <div><span class="text-neutral-600">EPS //</span> <span class="text-white">{{ randomAnime.episodes || 'N/A' }}</span></div>
                  <div><span class="text-neutral-600">YEAR //</span> <span class="text-white">{{ randomAnime.year || 'N/A' }}</span></div>
                </div>
                <p class="text-sm text-neutral-400 leading-relaxed line-clamp-3 mb-6">{{ randomAnime.synopsis || 'Sinopsis tidak tersedia di database.' }}</p>
              </div>
              <button @click="handleInteraction(() => openModal(randomAnime!))" @mouseenter="playSound('hover')" class="self-start px-8 py-3 border border-neutral-600 hover:border-white text-white text-xs font-mono uppercase tracking-widest hover:bg-white hover:text-black transition-colors">[ READ_FULL_REPORT ]</button>
            </div>
          </div>
        </Transition>
      </div>

      <div v-show="activeMenu === 'SYSTEM'" class="min-h-[60vh] p-8 md:p-12 flex flex-col gap-12">
        <div>
          <h2 class="typography-outfit text-3xl font-bold mb-2 uppercase tracking-widest text-white border-b border-neutral-800 pb-4">Data Grid Analysis</h2>
          <p class="font-mono text-xs text-neutral-500 mb-10 tracking-widest uppercase">Top 10 Genres Across Database</p>
          <div v-if="isSystemLoading" class="flex items-center h-[20vh]">
            <div class="animate-pulse font-mono text-xs tracking-widest text-neutral-600">ANALYZING_DATA_STRUCTURE...</div>
          </div>
          <div v-else class="space-y-4">
            <div v-for="(stat, index) in genreStats" :key="stat.name" @mouseenter="playSound('hover')" class="flex flex-col md:flex-row md:items-center gap-2 md:gap-4 font-mono text-xs group cursor-crosshair">
              <div class="w-full md:w-48 flex justify-between md:justify-start gap-4 text-neutral-400 group-hover:text-white transition-colors">
                <span class="text-neutral-600">0{{ index + 1 }}</span>
                <span class="tracking-widest">{{ stat.name }}</span>
              </div>
              <div class="flex items-center gap-3 w-full border-l md:border-l-0 border-neutral-800 pl-2 md:pl-0">
                <div class="text-white/80 overflow-hidden text-clip whitespace-nowrap group-hover:text-white transition-colors" style="line-height: 1;">{{ stat.asciiBar }}</div>
                <span class="text-neutral-600 text-[10px] tabular-nums group-hover:text-white">[{{ stat.count.toLocaleString() }}]</span>
              </div>
            </div>
          </div>
        </div>
        <div class="border border-neutral-800 bg-black p-6 font-mono text-xs overflow-hidden relative">
          <div class="absolute top-0 right-0 bg-neutral-800 text-neutral-400 px-2 py-1 text-[9px] tracking-widest uppercase">KERNEL_LOG</div>
          <div class="h-40 overflow-y-auto flex flex-col justify-end gap-1.5 text-neutral-500 mt-4 terminal-scroll">
            <TransitionGroup name="terminal-list">
              <div v-for="log in systemLogs" :key="log.id" class="tracking-wider flex">
                <span class="text-green-500 mr-2">></span>
                <span>{{ log.displayedText }}<span class="animate-pulse bg-green-500 text-transparent ml-0.5 inline-block w-1.5 h-3 translate-y-0.5">_</span></span>
              </div>
            </TransitionGroup>
          </div>
        </div>
      </div>
    </div>

    <Transition name="brutalist-fade">
      <div v-if="isModalOpen && selectedAnime" class="fixed inset-0 w-full h-full bg-black/95 z-[60] flex items-center justify-center p-0 md:p-6 backdrop-blur-sm" @click.self="handleInteraction(closeModal)">
        <Transition name="brutalist-slide">
          <div v-if="isModalOpen" class="bg-black rounded-none w-full max-w-5xl h-full md:max-h-[85vh] overflow-hidden shadow-none border border-neutral-700 relative flex flex-col">
            <button @click="handleInteraction(closeModal)" @mouseenter="playSound('hover')" class="absolute top-0 right-0 text-white hover:text-black hover:bg-white z-10 border-l border-b border-neutral-700 p-4 transition-colors">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l18 18" /></svg>
            </button>
            <div class="grow overflow-y-auto">
              <div class="grid grid-cols-1 md:grid-cols-[320px,1fr] gap-0">
                <div class="p-8 border-b md:border-b-0 md:border-r border-neutral-700 bg-neutral-950 flex flex-col items-center">
                  <img :src="selectedAnime.images.webp.large_image_url" :alt="selectedAnime.title" class="w-full rounded-none shadow-none border border-neutral-700 mb-8 object-cover aspect-[3/4]">
                  
                  <div class="w-full mb-6 border border-neutral-800 bg-black p-4 relative group">
                    <span class="absolute top-2 left-2 text-[8px] font-mono text-neutral-600 tracking-widest">DATA_METRICS</span>
                    <svg viewBox="0 0 150 150" class="w-full h-auto mt-4 drop-shadow-[0_0_5px_rgba(0,255,0,0.4)] group-hover:scale-105 transition-transform duration-500">
                      <polygon points="75,25 122.5,60 104,115 46,115 27.5,60" fill="none" stroke="#222" stroke-width="1" />
                      <polygon points="75,40 108,65 95,103 55,103 42,65" fill="none" stroke="#333" stroke-width="1" />
                      <line x1="75" y1="75" x2="75" y2="25" stroke="#333" stroke-width="1" />
                      <line x1="75" y1="75" x2="122.5" y2="60" stroke="#333" stroke-width="1" />
                      <line x1="75" y1="75" x2="104" y2="115" stroke="#333" stroke-width="1" />
                      <line x1="75" y1="75" x2="46" y2="115" stroke="#333" stroke-width="1" />
                      <line x1="75" y1="75" x2="27.5" y2="60" stroke="#333" stroke-width="1" />
                      
                      <polygon 
                        :points="getRadarCoordinates(selectedAnime)" 
                        fill="rgba(0, 255, 0, 0.2)" 
                        stroke="#0f0" 
                        stroke-width="1.5" 
                      />
                    </svg>
                  </div>

                  <div class="w-full space-y-4 text-xs font-mono text-neutral-500 tracking-wide">
                    <div class="flex justify-between border-b border-neutral-800 pb-2"><span class="uppercase">SCORE</span><span class="font-bold text-white">⭐ {{ selectedAnime.score || 'N/A' }} / 10</span></div>
                    <div class="flex justify-between border-b border-neutral-800 pb-2"><span class="uppercase">TYPE</span><span class="font-semibold text-gray-200">{{ selectedAnime.type }}</span></div>
                    <div class="flex justify-between border-b border-neutral-800 pb-2"><span class="uppercase">EPISODES</span><span class="font-semibold text-gray-200">{{ selectedAnime.episodes || '?' }}</span></div>
                    <div class="flex justify-between border-b border-neutral-800 pb-2"><span class="uppercase">STATUS</span><span class="font-semibold" :class="selectedAnime.status === 'Currently Airing' ? 'text-green-400' : 'text-gray-200'">{{ selectedAnime.status }}</span></div>
                  </div>
                </div>
                <div class="p-8 md:p-10">
                  <span class="text-sm typography-outfit text-neutral-600 font-light uppercase tracking-[0.4em] mb-3 block">{{ selectedAnime.year || 'Unknown Year' }}</span>
                  <h2 class="typography-outfit text-4xl md:text-5xl font-black mt-1 mb-6 leading-none tracking-tighter text-white">{{ selectedAnime.title }}</h2>
                  <div class="flex flex-wrap gap-2 mb-10 pb-6 border-b border-neutral-800">
                    <span v-for="genre in selectedAnime.genres" :key="genre.name" class="px-3 py-1 text-xs border border-neutral-600 text-neutral-300 font-medium">{{ genre.name }}</span>
                  </div>
                  <h3 class="typography-outfit text-xl font-bold mb-4 text-white uppercase tracking-wider">Synopsis / <span class="font-light text-neutral-600">Overview</span></h3>
                  <p class="text-neutral-400 leading-relaxed text-sm whitespace-pre-line font-normal">{{ selectedAnime.synopsis || 'Tidak ada sinopsis tersedia untuk anime ini.' }}</p>
                </div>
              </div>
            </div>
          </div>
        </Transition>
      </div>
    </Transition>

    <Transition name="brutalist-fade">
      <div v-if="isCommandPaletteOpen" class="fixed inset-0 bg-black/90 z-[100] flex items-center justify-center p-4 backdrop-blur-sm" @click.self="isCommandPaletteOpen = false">
        <div class="w-full max-w-3xl border border-neutral-700 bg-black p-6 md:p-12 shadow-[0_0_30px_rgba(255,255,255,0.05)] relative">
          <button @click="isCommandPaletteOpen = false" class="absolute top-4 right-4 text-neutral-600 hover:text-white text-xs font-mono">[ ESC ]</button>
          <div class="text-neutral-500 font-mono text-xs tracking-[0.3em] mb-6 uppercase">System Override // Command Line Interface</div>
          <div class="flex items-center gap-4 border-b border-neutral-600 pb-2">
            <span class="text-3xl font-bold text-white">></span>
            <input 
              ref="commandInputRef" 
              v-model="commandInput" 
              @keyup.enter="executeCommand" 
              @input="playSound('typing')"
              type="text" 
              class="w-full bg-transparent text-2xl md:text-3xl text-white font-mono focus:outline-none placeholder:text-neutral-800" 
              placeholder="ENTER_COMMAND..." 
              autocomplete="off" 
              spellcheck="false"
            >
          </div>
          <div class="mt-8 grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-4 font-mono text-xs text-neutral-600">
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='go discover'; commandInputRef?.focus()">[ go discover ]</div>
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='go radar'; commandInputRef?.focus()">[ go radar ]</div>
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='go system'; commandInputRef?.focus()">[ go system ]</div>
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='search '; commandInputRef?.focus()">[ search &lt;query&gt; ]</div>
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='crt on'; commandInputRef?.focus()">[ crt on / off ]</div>
            <div class="hover:text-white cursor-pointer transition-colors" @click="commandInput='audio on'; commandInputRef?.focus()">[ audio on / off ]</div>
          </div>
        </div>
      </div>
    </Transition>

  </div>
</template>

<style>
nav button { writing-mode: vertical-rl; text-orientation: mixed; transform: rotate(180deg); }
.line-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }
.line-clamp-3 { display: -webkit-box; -webkit-line-clamp: 3; -webkit-box-orient: vertical; overflow: hidden; }
select { -webkit-appearance: none; -moz-appearance: none; text-indent: 1px; text-overflow: ''; }

.brutalist-fade-enter-active, .brutalist-fade-leave-active { transition: opacity 0.2s steps(4); }
.brutalist-fade-enter-from, .brutalist-fade-leave-to { opacity: 0; }
.brutalist-slide-enter-active, .brutalist-slide-leave-active { transition: all 0.3s cubic-bezier(0.165, 0.84, 0.44, 1); }
.brutalist-slide-enter-from, .brutalist-slide-leave-to { opacity: 0; transform: translateY(30px); }
.terminal-list-enter-active, .terminal-list-leave-active { transition: all 0.2s ease; }
.terminal-list-enter-from { opacity: 0; transform: translateY(10px); }
.terminal-list-leave-to { opacity: 0; transform: translateY(-10px); }
.terminal-scroll::-webkit-scrollbar { width: 4px; }
.terminal-scroll::-webkit-scrollbar-thumb { background: #333; }

.crt-mode { position: relative; overflow: hidden; text-shadow: 0 0 2px rgba(255, 255, 255, 0.5); }
.crt-mode::before { content: " "; display: block; position: fixed; top: 0; left: 0; bottom: 0; right: 0; background: linear-gradient(rgba(18, 16, 16, 0) 50%, rgba(0, 0, 0, 0.25) 50%), linear-gradient(90deg, rgba(255, 0, 0, 0.06), rgba(0, 255, 0, 0.02), rgba(0, 0, 255, 0.06)); z-index: 999; background-size: 100% 2px, 3px 100%; pointer-events: none; }
.crt-mode::after { content: " "; display: block; position: fixed; top: 0; left: 0; bottom: 0; right: 0; background: radial-gradient(circle, rgba(0,0,0,0) 60%, rgba(0,0,0,0.6) 100%); z-index: 998; pointer-events: none; animation: crt-flicker 0.15s infinite; }
@keyframes crt-flicker { 0% { opacity: 0.95; } 50% { opacity: 1; } 100% { opacity: 0.95; } }
.crt-mode .crt-flicker { animation: text-glitch 2s infinite linear alternate-reverse; }
@keyframes text-glitch { 0% { text-shadow: -2px 0 red, 2px 0 blue; transform: skewX(0deg); } 5% { text-shadow: 2px 0 red, -2px 0 blue; transform: skewX(1deg); } 10% { text-shadow: none; transform: skewX(0deg); } 100% { text-shadow: none; transform: skewX(0deg); } }
</style>