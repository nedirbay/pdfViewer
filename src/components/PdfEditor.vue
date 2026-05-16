<template>
  <div class="pdf-editor">
    <div class="toolbar">
      <input type="file" accept=".pdf" @change="loadPdf" hidden ref="fileInput" />
      <button class="tb-btn" @click="$refs.fileInput.click()">📂 Aç</button>
      <button class="tb-btn" @click="savePdf">💾 Sakla</button>
      <div class="separator" />
      <button
        v-for="tool in tools" :key="tool.id"
        :class="['tb-btn', { active: activeTool === tool.id }]"
        @click="setTool(tool.id)" :title="tool.label"
      >{{ tool.icon }}</button>
      <div class="separator" />
      <input type="color" v-model="strokeColor" class="color-pick" title="Reňk" />
      <input type="range" v-model="strokeWidth" min="1" max="20" class="range-pick" title="Galyňlyk" />
      <div class="separator" />
      <button class="tb-btn" @click="undo" :disabled="!canUndo">↩</button>
      <button class="tb-btn" @click="redo" :disabled="!canRedo">↪</button>
      <button class="tb-btn" @click="deleteSelected">🗑️</button>
    </div>

    <div class="main">
      <div class="pages-panel" :class="{ 'panel-closed': !showPagesPanel }">
        <div class="panel-header" @click="showPagesPanel = !showPagesPanel">
          <span>Sahypalar</span>
          <button class="toggle-btn">{{ showPagesPanel ? '◀' : '▶' }}</button>
        </div>
        <div v-show="showPagesPanel" class="thumbs-container">
          <div
            v-for="(_, i) in pageCount" :key="i"
            :class="['page-thumb', { active: currentPage === i + 1 }]"
            @click="goToPage(i + 1)"
          >
            <canvas :ref="el => { if(el) thumbRefs[i] = el }" class="thumb-canvas" />
            <span class="thumb-num">{{ i + 1 }}</span>
          </div>
        </div>
      </div>

      <div class="canvas-area" ref="canvasArea">
        <div class="canvas-wrapper">
          <canvas ref="pdfCanvas" class="pdf-layer" />
          <!-- <canvas v-show="!pdfDoc" ref="fabricCanvas" class="fabric-layer" /> -->
        </div>
      </div>

      <div class="properties-panel" :class="{ 'panel-closed': !showPropsPanel }">
        <div class="panel-header" @click="showPropsPanel = !showPropsPanel">
          <button class="toggle-btn" v-if="!showPropsPanel">◀</button>
          <span>Gözleg</span>
          <button class="toggle-btn" v-if="showPropsPanel">▶</button>
        </div>
        <div v-show="showPropsPanel" class="props-content">
          <!-- Gözleg (Search) -->
          <div class="search-section">
            <div class="search-input-wrapper">
              <input type="text" v-model="searchQuery" @input="searchPdf" placeholder="Zat gözle..." class="search-input" />
              <button v-if="searchQuery" class="clear-search-btn" @click="searchQuery = ''; searchPdf()" title="Arassala">&times;</button>
            </div>
            <div v-if="isSearching" class="search-status">Gözlenýär...</div>
            <div v-else-if="searchResults.length > 0" class="search-results">
              <div v-for="(res, idx) in searchResults" :key="idx" class="search-result-item" @click="goToPage(res.page)">
                <div class="res-page">Sahypa {{ res.page }}</div>
                <div class="res-snippet" v-html="res.snippet"></div>
              </div>
            </div>
            <div v-else-if="searchQuery.trim().length > 0" class="search-status">Netije tapylmady.</div>
          </div>

          <!-- Häsiýetler -->
          <div v-if="selectedObject" class="props-form">
            <label class="prop-label">Reňk</label>
            <input type="color" :value="selectedObject.fill || '#000000'"
                   @change="updateProp('fill', $event.target.value)" class="prop-color" />
            <label class="prop-label">Çyzgy reňki</label>
            <input type="color" :value="selectedObject.stroke || '#000000'"
                   @change="updateProp('stroke', $event.target.value)" class="prop-color" />
            <label class="prop-label">Aç-açanlyk</label>
            <input type="range" min="0" max="1" step="0.01"
                   :value="selectedObject.opacity ?? 1"
                   @change="updateProp('opacity', +$event.target.value)" class="prop-range" />
            <label class="prop-label">Çyzgy galyňlygy</label>
            <input type="range" min="1" max="30" step="1"
                   :value="selectedObject.strokeWidth ?? 1"
                   @change="updateProp('strokeWidth', +$event.target.value)" class="prop-range" />
            <template v-if="selectedObject.type === 'i-text'">
              <label class="prop-label">Şrift ölçegi</label>
              <input type="number" :value="selectedObject.fontSize ?? 16" min="8" max="120"
                     @change="updateProp('fontSize', +$event.target.value)" class="prop-input" />
            </template>
            <button class="delete-btn" @click="deleteSelected">Poz</button>
          </div>
        </div>
      </div>
    </div>

    <div class="statusbar">
      <span>Sahypa: {{ currentPage }} / {{ pageCount }}</span>
      <span class="zoom-label">Zoom: {{ Math.round(zoom * 100) }}%</span>
      <button class="tb-btn small" @click="zoom = Math.max(0.25, zoom - 0.1)">−</button>
      <button class="tb-btn small" @click="zoom = 1">100%</button>
      <button class="tb-btn small" @click="zoom = Math.min(4, zoom + 0.1)">+</button>
    </div>
  </div>
</template>

<script setup>
import { ref, shallowRef, watch, computed, nextTick } from 'vue'
import * as pdfjsLib from 'pdfjs-dist'
import { fabric } from 'fabric'
import { PDFDocument } from 'pdf-lib'
import { saveAs } from 'file-saver'

pdfjsLib.GlobalWorkerOptions.workerSrc =
  new URL('pdfjs-dist/build/pdf.worker.min.mjs', import.meta.url).toString()

const pdfDoc      = shallowRef(null)
const pdfBytes    = ref(null)
const currentPage = ref(1)
const pageCount   = ref(0)
const zoom        = ref(1)
const activeTool  = ref('select')
const strokeColor = ref('#e53e3e')
const strokeWidth = ref(3)
const selectedObject = ref(null)
const history     = ref([])
const historyIndex = ref(-1)
const showPagesPanel = ref(true)
const showPropsPanel = ref(true)

// Search feature
const searchQuery = ref('')
const searchResults = ref([])
const isSearching = ref(false)
let searchTimeout = null

const pdfCanvas    = ref(null)
const fabricCanvas = ref(null)
const thumbRefs    = ref([])
let   fab          = null

const canUndo = computed(() => historyIndex.value > 0)
const canRedo = computed(() => historyIndex.value < history.value.length - 1)

const tools = [
  { id: 'select',    icon: '↖',  label: 'Saýla'    },
  { id: 'pen',       icon: '✏️', label: 'Galamça'  },
  { id: 'highlight', icon: '🖊', label: 'Bellemek' },
  { id: 'text',      icon: 'T',  label: 'Ýazgy'    },
  { id: 'rect',      icon: '▭',  label: 'Dörtburç' },
  { id: 'circle',    icon: '○',  label: 'Tegelek'  },
  { id: 'line',      icon: '╱',  label: 'Çyzy'     },
]

async function loadPdf(event) {
  const file = event.target.files[0]
  if (!file) return
  const buffer = await file.arrayBuffer()
  pdfBytes.value = buffer.slice(0)
  pdfDoc.value   = await pdfjsLib.getDocument({ data: buffer }).promise
  pageCount.value = pdfDoc.value.numPages
  await nextTick()
  await renderPage(1)
  renderThumbs()
}

async function renderPage(num) {
  if (!pdfDoc.value) return
  const page     = await pdfDoc.value.getPage(num)
  const viewport = page.getViewport({ scale: zoom.value })
  const canvas   = pdfCanvas.value
  canvas.width   = viewport.width
  canvas.height  = viewport.height
  await page.render({ canvasContext: canvas.getContext('2d'), viewport }).promise
  initFabric(viewport.width, viewport.height)
}

function initFabric(w, h) {
  if (fab) fab.dispose()
  fab = new fabric.Canvas(fabricCanvas.value, {
    width: w, height: h,
    isDrawingMode: false,
    selection: true,
    backgroundColor: 'transparent',
  })
  fab.on('selection:created', e  => { selectedObject.value = e.selected[0] })
  fab.on('selection:updated', e  => { selectedObject.value = e.selected[0] })
  fab.on('selection:cleared',  () => { selectedObject.value = null })
  fab.on('object:modified',    saveHistory)
  fab.on('path:created',       saveHistory)
  fab.on('mouse:down', handleMouseDown)
}

let isDrawingShape = false
let startX = 0, startY = 0
let activeShape = null

function handleMouseDown(opt) {
  if (!fab) return
  const p = fab.getPointer(opt.e)
  startX = p.x; startY = p.y

  if (activeTool.value === 'text') {
    const t = new fabric.IText('Ýaz...', {
      left: startX, top: startY,
      fontSize: 18, fill: strokeColor.value,
      fontFamily: 'Arial', editable: true,
    })
    fab.add(t)
    fab.setActiveObject(t)
    t.enterEditing()
    saveHistory()
    return
  }

  if (['rect','circle','line'].includes(activeTool.value)) {
    isDrawingShape = true
    fab.selection = false
    fab.on('mouse:move', handleMouseMove)
    fab.on('mouse:up',   handleMouseUp)
  }
}

function handleMouseMove(opt) {
  if (!isDrawingShape || !fab) return
  const p = fab.getPointer(opt.e)
  const w = p.x - startX, h = p.y - startY
  if (activeShape) fab.remove(activeShape)

  const base = {
    left: startX, top: startY,
    stroke: strokeColor.value,
    strokeWidth: +strokeWidth.value,
    fill: 'transparent',
    selectable: false,
  }
  if (activeTool.value === 'rect')
    activeShape = new fabric.Rect({ ...base, width: w, height: h })
  else if (activeTool.value === 'circle')
    activeShape = new fabric.Ellipse({ ...base, rx: Math.abs(w / 2), ry: Math.abs(h / 2) })
  else if (activeTool.value === 'line')
    activeShape = new fabric.Line([startX, startY, p.x, p.y], base)

  fab.add(activeShape)
  fab.renderAll()
}

function handleMouseUp() {
  isDrawingShape = false
  if (fab) fab.selection = true
  if (activeShape) { activeShape.selectable = true; activeShape = null }
  fab?.off('mouse:move', handleMouseMove)
  fab?.off('mouse:up',   handleMouseUp)
  saveHistory()
}

function setTool(tool) {
  activeTool.value = tool
  if (!fab) return
  fab.isDrawingMode = tool === 'pen' || tool === 'highlight'
  if (tool === 'pen') {
    fab.freeDrawingBrush = new fabric.PencilBrush(fab)
    fab.freeDrawingBrush.color = strokeColor.value
    fab.freeDrawingBrush.width = +strokeWidth.value
  } else if (tool === 'highlight') {
    fab.freeDrawingBrush = new fabric.PencilBrush(fab)
    fab.freeDrawingBrush.color = 'rgba(255,230,0,0.35)'
    fab.freeDrawingBrush.width = 22
  }
}

function updateProp(prop, value) {
  const obj = fab?.getActiveObject()
  if (!obj) return
  obj.set(prop, value)
  fab.renderAll()
  selectedObject.value = { ...obj.toObject(), type: obj.type }
}

function saveHistory() {
  if (!fab) return
  history.value = history.value.slice(0, historyIndex.value + 1)
  history.value.push(JSON.stringify(fab.toJSON()))
  historyIndex.value++
}

function undo() {
  if (!canUndo.value || !fab) return
  historyIndex.value--
  fab.loadFromJSON(JSON.parse(history.value[historyIndex.value]), () => fab.renderAll())
}

function redo() {
  if (!canRedo.value || !fab) return
  historyIndex.value++
  fab.loadFromJSON(JSON.parse(history.value[historyIndex.value]), () => fab.renderAll())
}

function deleteSelected() {
  fab?.getActiveObjects().forEach(o => fab.remove(o))
  fab?.discardActiveObject()
  fab?.renderAll()
  saveHistory()
}

async function savePdf() {
  if (!pdfBytes.value || !pdfCanvas.value) return
  const merged = document.createElement('canvas')
  merged.width  = pdfCanvas.value.width
  merged.height = pdfCanvas.value.height
  const ctx = merged.getContext('2d')
  ctx.drawImage(pdfCanvas.value, 0, 0)
  const fabEl = fab?.getElement()
  if (fabEl) ctx.drawImage(fabEl, 0, 0)

  const pngData  = merged.toDataURL('image/png')
  const imgBytes = await fetch(pngData).then(r => r.arrayBuffer())
  const libDoc   = await PDFDocument.load(pdfBytes.value)
  const pages    = libDoc.getPages()
  const pg       = pages[currentPage.value - 1]
  const { width, height } = pg.getSize()
  const pngImage = await libDoc.embedPng(imgBytes)
  pg.drawImage(pngImage, { x: 0, y: 0, width, height })
  const out = await libDoc.save()
  saveAs(new Blob([out], { type: 'application/pdf' }), 'edited.pdf')
}

async function renderThumbs() {
  for (let i = 0; i < pageCount.value; i++) {
    const page = await pdfDoc.value.getPage(i + 1)
    const vp   = page.getViewport({ scale: 0.22 })
    const c    = thumbRefs.value[i]
    if (!c) continue
    c.width  = vp.width
    c.height = vp.height
    await page.render({ canvasContext: c.getContext('2d'), viewport: vp }).promise
  }
}

function goToPage(num) {
  currentPage.value = num
  renderPage(num)
}

// PDF Text Search
async function searchPdf() {
  clearTimeout(searchTimeout)
  if (!searchQuery.value.trim()) {
    searchResults.value = []
    isSearching.value = false
    return
  }

  // Debounce the search to avoid blocking UI on every keystroke
  searchTimeout = setTimeout(async () => {
    isSearching.value = true
    const query = searchQuery.value.trim().toLowerCase()
    const results = []

    if (!pdfDoc.value) {
      isSearching.value = false
      return
    }

    // Loop through all pages and extract text
    try {
      for (let i = 1; i <= pageCount.value; i++) {
        const page = await pdfDoc.value.getPage(i)
        const textContent = await page.getTextContent()
        const strings = textContent.items.map(item => item.str)
        const fullText = strings.join(' ')
        const lowerText = fullText.toLowerCase()

        let startIndex = 0
        let matchIndex
        
        while ((matchIndex = lowerText.indexOf(query, startIndex)) !== -1) {
          // Extract a snippet around the match
          const snippetStart = Math.max(0, matchIndex - 30)
          const snippetEnd = Math.min(fullText.length, matchIndex + query.length + 30)
          let snippet = fullText.substring(snippetStart, snippetEnd)
          
          // Highlight the match (case-insensitive replace using regex)
          const regex = new RegExp(`(${query})`, 'gi')
          snippet = snippet.replace(regex, '<mark>$1</mark>')
          
          if (snippetStart > 0) snippet = '...' + snippet
          if (snippetEnd < fullText.length) snippet += '...'

          results.push({
            page: i,
            snippet: snippet
          })

          startIndex = matchIndex + query.length
          // Limit results per page if there are too many (optional, let's just grab all for now)
        }
      }
    } catch (err) {
      console.error('Search error:', err)
    }

    searchResults.value = results
    isSearching.value = false
  }, 500) // 500ms debounce
}

watch(zoom, () => renderPage(currentPage.value))
</script>

<style scoped>

* { box-sizing: border-box; margin: 0; padding: 0; }

.pdf-editor {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100vw;
  height: 100vh;
  z-index: 9999;
  display: flex;
  flex-direction: column;
  background: #f8f9fa;
  color: #111;
  font-family: 'Segoe UI', system-ui, sans-serif;
  font-size: 13px;
  overflow: hidden;
}

/* ── Toolbar ── */
.toolbar {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 6px 10px;
  background: #ffffff;
  border-bottom: 1px solid #e0e0e0;
  flex-shrink: 0;
  flex-wrap: wrap;
}

.tb-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 32px;
  height: 32px;
  padding: 0 8px;
  background: #f0f0f0;
  border: 1px solid #dcdcdc;
  border-radius: 6px;
  color: #333;
  cursor: pointer;
  font-size: 13px;
  transition: background 0.15s, color 0.15s, border-color 0.15s;
  white-space: nowrap;
}
.tb-btn:hover  { background: #e0e0e0; color: #000; }
.tb-btn.active { background: #007bff; border-color: #007bff; color: #fff; }
.tb-btn:disabled { opacity: 0.35; cursor: not-allowed; }
.tb-btn.small  { min-width: 28px; height: 28px; font-size: 12px; }

.separator {
  width: 1px;
  height: 24px;
  background: #e0e0e0;
  margin: 0 4px;
  flex-shrink: 0;
}

.color-pick {
  width: 32px;
  height: 32px;
  padding: 2px;
  border: 1px solid #dcdcdc;
  border-radius: 6px;
  background: #fff;
  cursor: pointer;
}

.range-pick {
  width: 80px;
  accent-color: #007bff;
}

/* ── Main layout ── */
.main {
  display: flex;
  flex: 1;
  overflow: hidden;
}

/* ── Pages panel ── */
.pages-panel {
  width: 220px;
  flex-shrink: 0;
  background: #ffffff;
  border-right: 1px solid #e0e0e0;
  display: flex;
  flex-direction: column;
  transition: width 0.3s ease;
}
.pages-panel.panel-closed {
  width: 40px;
}

.panel-header {
  padding: 10px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  background: #f8f9fa;
  cursor: pointer;
  font-weight: 600;
  font-size: 12px;
  color: #333;
  user-select: none;
  border-bottom: 1px solid #e0e0e0;
}
.panel-closed .panel-header span {
  display: none;
}
.toggle-btn {
  background: none;
  border: none;
  color: #555;
  cursor: pointer;
  font-size: 14px;
}

.thumbs-container {
  flex: 1;
  overflow-y: auto;
  padding: 8px 6px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.thumbs-container::-webkit-scrollbar { width: 15px; }
.thumbs-container::-webkit-scrollbar-track { background: #f8f9fa; }
.thumbs-container::-webkit-scrollbar-thumb { background: #ccc; border-radius: 4px; }

.page-thumb {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  padding: 6px 4px;
  border: 1px solid transparent;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.15s, border-color 0.15s;
}
.page-thumb:hover  { background: #f0f0f0; }
.page-thumb.active { border-color: #007bff; background: #e6f2ff; }

.thumb-canvas {
  width: 100%;
  max-width: 180px;
  border-radius: 4px;
  background: #fff;
  display: block;
  box-shadow: 0 4px 12px rgba(0,0,0,0.25);
}

.thumb-num {
  font-size: 11px;
  color: #555;
}
.page-thumb.active .thumb-num { color: #007bff; font-weight: bold; }

/* ── Canvas area ── */
.canvas-area {
  flex: 1;
  overflow: auto;
  background: #f0f2f5;
  display: flex;
  align-items: flex-start;
  justify-content: center;
  padding: 24px;
}
.canvas-area::-webkit-scrollbar       { width: 8px; height: 8px; }
.canvas-area::-webkit-scrollbar-track { background: #f0f2f5; }
.canvas-area::-webkit-scrollbar-thumb { background: #ccc; border-radius: 4px; }

.canvas-wrapper {
  position: relative;
  box-shadow: 0 4px 16px rgba(0,0,0,0.15);
  border-radius: 2px;
  display: flex;
  flex-direction: column;
  background: #fff;
}

.pdf-layer,
.fabric-layer {
  display: block;
}
.fabric-layer {
  position: absolute;
  top: 0;
  left: 0;
}

/* ── Properties panel ── */
.properties-panel {
  width: 260px;
  flex-shrink: 0;
  background: #ffffff;
  border-left: 1px solid #e0e0e0;
  display: flex;
  flex-direction: column;
  transition: width 0.3s ease;
}
.properties-panel.panel-closed {
  width: 40px;
}

.props-content {
  flex: 1;
  padding: 12px 10px;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

.search-section {
  display: flex;
  flex-direction: column;
  gap: 8px;
  border-bottom: 1px solid #e0e0e0;
  padding-bottom: 12px;
  flex: 1;
  min-height: 0;
}

.search-input-wrapper {
  position: relative;
  display: flex;
  align-items: center;
}

.search-input {
  width: 100%;
  padding: 6px 28px 6px 10px;
  border: 1px solid #dcdcdc;
  border-radius: 6px;
  font-size: 13px;
  outline: none;
}
.search-input:focus {
  border-color: #007bff;
}

.clear-search-btn {
  position: absolute;
  right: 6px;
  background: transparent;
  border: none;
  color: #999;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 20px;
  height: 20px;
  border-radius: 50%;
}
.clear-search-btn:hover {
  color: #333;
  background: #f0f0f0;
}

.search-status {
  font-size: 12px;
  color: #777;
  text-align: center;
}

.search-results {
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
  overflow-y: auto;
  padding-right: 4px;
}
.search-results::-webkit-scrollbar { width: 15px; }
.search-results::-webkit-scrollbar-track { background: #f8f9fa; }
.search-results::-webkit-scrollbar-thumb { background: #ccc; border-radius: 4px; }

.search-result-item {
  background: #f8f9fa;
  border: 1px solid #e0e0e0;
  border-radius: 6px;
  padding: 8px;
  cursor: pointer;
  transition: background 0.15s;
}
.search-result-item:hover {
  background: #e6f2ff;
  border-color: #007bff;
}

.res-page {
  font-size: 11px;
  font-weight: 600;
  color: #007bff;
  margin-bottom: 4px;
}

.res-snippet {
  font-size: 11px;
  color: #555;
  line-height: 1.4;
  word-break: break-word;
}
.res-snippet :deep(mark) {
  background-color: rgba(255, 230, 0, 0.6);
  color: #000;
  padding: 0 2px;
  border-radius: 2px;
}

.props-hint {
  font-size: 12px;
  color: #777;
  text-align: center;
  margin-top: 24px;
}

.props-form {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.prop-label {
  font-size: 11px;
  color: #555;
  margin-top: 4px;
}

.prop-color {
  width: 100%;
  height: 30px;
  border: 1px solid #dcdcdc;
  border-radius: 6px;
  background: #fff;
  padding: 2px;
  cursor: pointer;
}

.prop-range {
  width: 100%;
  accent-color: #007bff;
}

.prop-input {
  width: 100%;
  padding: 4px 8px;
  background: #fff;
  border: 1px solid #dcdcdc;
  border-radius: 6px;
  color: #111;
  font-size: 13px;
}
.prop-input:focus { outline: none; border-color: #007bff; }

.delete-btn {
  margin-top: 8px;
  padding: 6px;
  background: transparent;
  border: 1px solid #dc3545;
  border-radius: 6px;
  color: #dc3545;
  cursor: pointer;
  font-size: 12px;
  transition: background 0.15s;
}
.delete-btn:hover { background: #dc3545; color: #fff; }

/* ── Status bar ── */
.statusbar {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 4px 12px;
  background: #ffffff;
  border-top: 1px solid #e0e0e0;
  font-size: 12px;
  color: #555;
  flex-shrink: 0;
}

.zoom-label { margin-left: auto; }
</style>