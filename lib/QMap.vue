<template>
  <q-card class="q-mb-md bg-transparent" flat>
    <q-card-section class="q-pa-none">
      <div ref="frame" :style="`position: relative; padding: 0px; height: ${mapHeight};`">
        <div :id="containerId" style="top: 0; bottom: 0; height: 100%; width: 100%; border-radius: 4px; box-shadow: 0 1px 5px rgba(0 0 0 / 20%), 0 2px 2px rgb(0 0 0 / 14%), 0 3px 1px -2px rgb(0 0 0 / 12%);"></div>
        <slot v-if="mapboxgl && map"></slot>

        <!-- style-switch-position overlay: the Streets / Satellite / 3D switch over the top left of the map.
             An open marker panel covers it -->
        <div
          v-if="switchOverlay && modeOptions.length > 1"
          class="mapboxgl-ctrl-group q-map-style-overlay"
          role="group"
          aria-label="Map style"
        >
          <button
            v-for="option in modeOptions"
            :key="option.value"
            type="button"
            class="q-map-style-overlay__button"
            :class="{ 'q-map-style-overlay__button--on': mode === option.value }"
            :aria-pressed="mode === option.value ? 'true' : 'false'"
            @click="mode !== option.value && (mode = option.value, render())"
          >{{ option.label }}</button>
        </div>

        <!-- marker-panel: the clicked marker's details, in a panel over the left of the map -->
        <div
          v-if="panel"
          ref="panel"
          class="q-map-panel"
          :class="{ 'q-map-panel--phone': $q.screen.lt.sm }"
          :style="{ '--q-map-panel-width': `${Number(panelWidth) > 0 ? Number(panelWidth) : 320}px`, '--q-map-focus': focusColor || '#ffdd00' }"
          role="region"
          :aria-label="panel.lines[0] || t('details')"
        >
          <div class="q-map-panel__head">
            <div class="q-map-panel__title">{{ panel.lines[0] }}</div>
            <button
              type="button"
              class="q-map-panel__close"
              :aria-label="t('close')"
              @click="closePanel"
            >
              <svg width="16" height="16" viewBox="0 0 16 16" aria-hidden="true"><path d="M3 3l10 10M13 3L3 13" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg>
            </button>
          </div>
          <div
            ref="panelBody"
            class="q-map-panel__body"
            @scroll="checkPanelScroll"
          >
            <div
              v-for="(line, i) in panel.lines.slice(1)"
              :key="i"
              class="q-map-panel__line"
              :style="{ color: panel.secondaryColor }"
            >{{ line }}</div>
            <div v-if="panel.tags && panel.tags.length" class="q-map-panel__tags">
              <span
                v-for="(tag, i) in panel.tags"
                :key="'tag' + i"
                class="status-tag q-map-panel__tag"
                :class="'bg-' + (tag.color || 'neutral') + '-container'"
              ><q-icon v-if="tag.icon" :name="tag.icon" aria-hidden="true" /><span>{{ tag.text }}</span></span>
            </div>
          </div>
          <div
            v-if="panelMore"
            class="q-map-panel__more"
            aria-hidden="true"
          >{{ t('scrollForMore') }}</div>
          <div
            v-if="panel.actionLabel"
            class="q-map-panel__actions"
          >
            <button
              type="button"
              class="q-map-panel__action"
              :style="{ background: panel.actionColor, color: panel.actionTextColor }"
              @click="panelAction"
            >{{ panel.actionLabel }}</button>
          </div>
        </div>
      </div>
    </q-card-section>

    <q-card-actions v-if="!switchOverlay && modeOptions.length > 1" align="around">
      <q-btn-toggle
          class="button-toggle"
          v-if="modeOptions.length > 1"
          v-model="mode"
          :options="modeOptions"
          size="sm"
          @update:model-value="render"
          unelevated
          toggle-color="white"
          toggle-text-color="primary"
          color="light"
          text-color="dark"
          no-caps
      />
    </q-card-actions>
  </q-card>
</template>

<script>
/* eslint-disable vue/no-unused-components */
import { ref } from 'vue'
import mapboxgl from 'mapbox-gl'
import 'mapbox-gl/dist/mapbox-gl.css'
import { v4 as uuidv4 } from 'uuid'
import QMapCircle from './QMapCircle'
import findPosition from './find-position'

export default {
  name: 'QMap',
  // panelClose: the side panel was closed, with the id of the marker it was showing
  emits: ['zoom', 'panelClose'],
  props: [
    'defaultCentreToGeolocation',
    'centre-longitude',
    'centre-latitude',
    'locked',
    'draggable',
    'id',
    'mapFlyTo',
    // Closest zoom when fitting several markers into view, so markers at (nearly) the same spot
    // don't zoom right in. Default 17 (street level)
    'fitMaxZoom',
    // Pans the map (keeping the zoom) so a point shows clear of something drawn over the map, e.g. a side panel:
    // { longitude, latitude, paddingLeft, paddingTop, paddingRight, paddingBottom } in px. Without a point it only changes the padding
    'focusOn',
    // Mapbox access token. Default: process.env.MAPBOX_ACCESS_TOKEN
    'accessToken',
    // Map styles to switch between: [{ value, label, style, pitch?, bearing? }]. Default: Streets, Satellite, 3D Buildings.
    // One style hides the switch
    'mapStyles',
    // Where the style switch goes: 'below' the map (default) or 'overlay' on the map, top left
    'styleSwitchPosition',
    // Starting zoom (default 16), zoom when flying to a point (default 15), and when centred on the user's location (default 9)
    'zoom',
    'flyToZoom',
    'geolocationZoom',
    // Map height (CSS). Default 50vh, or 300px on small screens
    'height',
    // marker-panel width in px (default 320), focus outline colour (default #ffdd00)
    'panelWidth',
    'focusColor',
    // Wording: { close, scrollForMore, details, recentreSelected, recentreStart }
    'text',
    // Recentre button under the zoom buttons: back to the selected marker, or the starting view if none is selected.
    // Default true; false hides it. Never shown on a locked map that can't be dragged
    'recentre',
    // Show a clicked marker's details in a panel over the left of the map (moving the map so the marker stays in view),
    // instead of a popup next to the marker
    'markerPanel'
  ],
  provide () {
    return {
      getMapInstance: () => ({ map: this.map, mapboxgl: this.mapboxgl }),
      openMarkerPanel: this.markerPanel ? content => this.openPanel(content) : null,
      // Markers with selected set say where they are, for the recentre button
      setSelectedPoint: (id, position) => this.setSelectedPoint(id, position),
      markerPanelId: () => (this.panel ? this.panel.id : null)
    }
  },
  components: { QMapCircle },
  setup () {
    return {
      ready: ref(false),
      map: ref(null),
      mapboxgl: ref(null),
      containerId: uuidv4(),
      mode: ref(null)
    }
  },
  computed: {
    switchOverlay () {
      return this.styleSwitchPosition === 'overlay'
    },
    styleOptions () {
      const list = Array.isArray(this.mapStyles) ? this.mapStyles.filter(o => o && o.value && o.style) : []
      return list.length ? list : DEFAULT_STYLES
    },
    modeOptions () {
      return this.styleOptions.map(o => ({ label: o.label || o.value, value: o.value }))
    },
    // The selected marker the recentre button goes back to (the latest one, if several)
    selectedPoint () {
      const points = Object.values(this.selectedPoints)
      return points.length ? points[points.length - 1] : null
    },
    showRecentre () {
      return this.recentre !== false && this.recentre !== 'false' && (!this.locked || this.draggable)
    },
    mapHeight () {
      if (typeof this.height === 'string' && this.height.trim()) return this.height.trim()
      if (Number(this.height) > 0) return `${Number(this.height)}px`
      return this.$q.screen.gt.sm ? '50vh' : '300px'
    }
  },
  data () {
    return {
      components: [],
      center: [0, 0],
      bounds: null,
      panel: null,
      panelMore: false,
      selectedPoints: {},
      startView: null
    }
  },
  watch: {
    selectedPoint () {
      this.updateRecentreLabel()
    },
    focusOn: {
      handler (focus) {
        if (!this.map || !focus) return
        const px = v => (Number(v) > 0 ? Number(v) : 0)
        const options = {
          duration: 400,
          padding: { top: px(focus.paddingTop), right: px(focus.paddingRight), bottom: px(focus.paddingBottom), left: px(focus.paddingLeft) }
        }
        if (Number.isFinite(Number(focus.longitude)) && Number.isFinite(Number(focus.latitude))) {
          options.center = [Number(focus.longitude), Number(focus.latitude)]
        }
        this.map.easeTo(options)
      },
      deep: true
    },
    mapFlyTo: {
      handler (center) {
        if (!this.map) {
          return
        }

        if (!Array.isArray(center)) {
          return
        }

        if (center.length !== 2) {
          return
        }

        this.map.flyTo({ center, zoom: positiveNumber(this.flyToZoom, 15) })
      },
      deep: true
    }
  },
  methods: {
    t (key) {
      return (this.text && typeof this.text[key] === 'string') ? this.text[key] : DEFAULT_TEXT[key]
    },
    setSelectedPoint (id, position) {
      const next = { ...this.selectedPoints }
      if (Array.isArray(position) && position.length === 2 && position.every(n => Number.isFinite(Number(n)))) {
        next[id] = position.map(Number)
      } else {
        delete next[id]
      }
      this.selectedPoints = next
    },
    // Back to the selected marker (at least the starting zoom), otherwise to the starting view
    recentreMap () {
      if (!this.map) return
      const start = this.startView || { center: this.map.getCenter(), zoom: this.map.getZoom() }
      if (this.selectedPoint) {
        this.map.easeTo({ center: this.selectedPoint, zoom: Math.max(this.map.getZoom(), start.zoom), duration: 600 })
      } else {
        this.map.easeTo({ center: start.center, zoom: start.zoom, duration: 600 })
      }
    },
    updateRecentreLabel () {
      const button = this.recentreButton
      if (!button) return
      const label = this.selectedPoint ? this.t('recentreSelected') : this.t('recentreStart')
      button.title = label
      button.setAttribute('aria-label', label)
    },
    addRecentreControl (map) {
      if (!this.showRecentre) return
      const vm = this
      this.recentreControl = {
        onAdd () {
          const box = document.createElement('div')
          box.className = 'mapboxgl-ctrl mapboxgl-ctrl-group'
          const button = document.createElement('button')
          button.type = 'button'
          button.className = 'q-map-recentre'
          button.innerHTML = '<svg width="20" height="20" viewBox="0 0 20 20" aria-hidden="true" style="display:block;margin:auto">' +
            '<circle cx="10" cy="10" r="5" fill="none" stroke="currentColor" stroke-width="2"/>' +
            '<circle cx="10" cy="10" r="1.8" fill="currentColor"/>' +
            '<path d="M10 1.5v3M10 15.5v3M1.5 10h3M15.5 10h3" stroke="currentColor" stroke-width="2" stroke-linecap="round"/></svg>'
          button.addEventListener('click', () => vm.recentreMap())
          box.appendChild(button)
          vm.recentreButton = button
          vm.updateRecentreLabel()
          this.box = box
          return box
        },
        onRemove () {
          if (this.box && this.box.parentNode) this.box.parentNode.removeChild(this.box)
          vm.recentreButton = null
        }
      }
      map.addControl(this.recentreControl)
    },
    openPanel (content) {
      this.panel = content
      this.$nextTick(() => {
        this.checkPanelScroll()
        const el = this.$refs.panel
        if (!this.map || !el) return
        const gap = 12
        const phone = this.$q.screen.lt.sm
        const height = this.map.getContainer().clientHeight
        this.map.easeTo({
          center: [content.longitude, content.latitude],
          duration: 400,
          padding: phone
            ? { top: Math.min(el.offsetHeight + gap * 2, Math.max(0, height - 60)), left: 0, right: 0, bottom: 0 }
            : { left: el.offsetWidth + gap * 2, top: 0, right: 0, bottom: 0 }
        })
      })
    },
    closePanel () {
      const id = this.panel ? this.panel.id : null
      this.panel = null
      if (id !== null) this.$emit('panelClose', { id })
      if (this.map) this.map.easeTo({ duration: 400, padding: { left: 0, top: 0, right: 0, bottom: 0 } })
    },
    panelAction () {
      const { onAction } = this.panel || {}
      this.closePanel()
      if (typeof onAction === 'function') onAction()
    },
    checkPanelScroll () {
      const body = this.$refs.panelBody
      this.panelMore = !!body && body.scrollTop + body.clientHeight < body.scrollHeight - 4
    },
    render () {
      if (!this.ready) {
        return
      }
      this.panel = null

      this.destroyMap()

      this.mapboxgl.accessToken = this.accessToken || process.env.MAPBOX_ACCESS_TOKEN

      const options = this.mapOptions()

      this.navigationControl = new this.mapboxgl.NavigationControl({ showCompass: false })

      const map = new this.mapboxgl.Map(options)
      map.addControl(this.navigationControl)
      this.addRecentreControl(map)
      map.locked = this.locked
      map.on('load', () => {
        // Where the map started (after fitting the markers), for the recentre button
        this.startView = { center: map.getCenter(), zoom: map.getZoom() }
        this.map = map
        this.$emit('zoom', map.getZoom())
      })
      // zoom event: the zoom level after each zoom, e.g. to group markers that would overlap
      map.on('zoomend', () => this.$emit('zoom', map.getZoom()))
    },
    destroyMap () {
      if (!this.map) {
        return
      }

      if (this.navigationControl) {
        this.map.removeControl(this.navigationControl)
      }
      if (this.recentreControl) {
        this.map.removeControl(this.recentreControl)
        this.recentreControl = null
      }

      this.map.remove()
      this.map = null
    },
    mapOptions () {
      const options = {
        container: this.containerId,
        center: this.center,
        bounds: this.bounds,
        fitBoundsOptions: { padding: 20, maxZoom: Number(this.fitMaxZoom) > 0 ? Number(this.fitMaxZoom) : 17 },
        interactive: !this.locked ? true : this.draggable,
        zoom: positiveNumber(this.zoom, 16)
      }

      if (this.defaultCentreToGeolocation) {
        options.zoom = positiveNumber(this.geolocationZoom, 9)
      }

      const chosen = this.styleOptions.find(o => o.value === this.mode) || this.styleOptions[0]
      options.style = chosen.style
      if (Number.isFinite(Number(chosen.pitch))) options.pitch = Number(chosen.pitch)
      if (Number.isFinite(Number(chosen.bearing))) options.bearing = Number(chosen.bearing)

      return options
    }
  },
  async mounted () {
    // Pinch to zoom over the map (or anything on it, like the panel) zooms the map, never the whole page.
    // Trackpad pinches arrive as ctrl + wheel; Safari also sends gesture events
    const frame = this.$refs.frame
    if (frame) {
      this.stopPageZoom = e => { if (e.ctrlKey || e.type.startsWith('gesture')) e.preventDefault() }
      frame.addEventListener('wheel', this.stopPageZoom, { passive: false })
      frame.addEventListener('gesturestart', this.stopPageZoom, { passive: false })
      frame.addEventListener('gesturechange', this.stopPageZoom, { passive: false })
    }
    if (!this.mode) this.mode = this.styleOptions[0].value
    this.mapboxgl = mapboxgl
    this.ready = true
    this.components = findComponents(this.$slots.default())
    const [center, bounds] = await findCentre(this, this.components)
    this.center = center
    this.bounds = bounds
    this.render()
  },
  beforeUnmount () {
    const frame = this.$refs.frame
    if (frame && this.stopPageZoom) {
      frame.removeEventListener('wheel', this.stopPageZoom)
      frame.removeEventListener('gesturestart', this.stopPageZoom)
      frame.removeEventListener('gesturechange', this.stopPageZoom)
    }
    this.destroyMap()
  }
}

const DEFAULT_STYLES = [
  { value: 'streets', label: 'Streets', style: 'mapbox://styles/mapbox/streets-v11' },
  { value: 'satellite', label: 'Satellite', style: 'mapbox://styles/mapbox/satellite-streets-v10' },
  { value: '3d', label: '3D Buildings', style: 'mapbox://styles/mapbox/light-v9', pitch: 45, bearing: -17.6 }
]

const DEFAULT_TEXT = {
  close: 'Close',
  scrollForMore: 'Scroll for more',
  details: 'Details',
  recentreSelected: 'Back to selected',
  recentreStart: 'Back to start'
}

function positiveNumber (value, fallback) {
  return Number(value) > 0 ? Number(value) : fallback
}

function findComponents (defaultSlots) {
  const components = []

  findComponentsIter(defaultSlots, components)

  return components
}

function findComponentsIter (vnodes, components) {
  for (const vnode of vnodes) {
    if (typeof vnode.type !== 'object') {
      if (Array.isArray(vnode.children)) {
        findComponentsIter(vnode.children, components)
      }

      continue
    }

    if (vnode.type.name !== 'QMapCircle') {
      continue
    }

    if (vnode.props.showMarker !== true) {
      continue
    }

    const position = findPosition(vnode.props)
    components.push(position)
  }
}

async function findCentre (qmap, positions) {
  if (positions.length) {
    if (positions.length === 1) {
      return [positions[0], null]
    }

    return [
      positions[0],
      bounds(positions)
    ]
  } else {
    if (qmap.defaultCentreToGeolocation) {
      try {
        const position = await getCurrentPosition()
        const { latitude, longitude } = position.coords
        return [[longitude, latitude], null]
      } catch (err) {
        console.log('error getting geolocation')
      }
    }

    if (qmap.centreLongitude && qmap.centreLatitude) {
      return [[qmap.centreLongitude, qmap.centreLatitude], null]
    }
  }

  return [[0, 0], null]
}

function bounds (positions) {
  return [
    minOf(positions, 0), minOf(positions, 1),
    maxOf(positions, 0), maxOf(positions, 1)
  ]
}

function minOf (positions, index) {
  return findOf(positions, index, Math.min)
}

function maxOf (positions, index) {
  return findOf(positions, index, Math.max)
}

function findOf (positions, index, fn) {
  const p = positions
      .map(p => p[index])
      .map(p => Number(p))
  return fn(...p)
}

function getCurrentPosition (options = {}) {
  return new Promise((resolve, reject) => {
    navigator.geolocation.getCurrentPosition(resolve, reject, options)
  })
}
</script>

<style>
/* Hover tooltips never take the pointer, so they can't flicker by covering their marker */
.q-map-tooltip { pointer-events: none; }
/* Looks like the zoom and recentre buttons: same 10px inset, 29px height, white group, 4px corners and ring */
.q-map-style-overlay {
  position: absolute; z-index: 1; top: 10px; left: 10px; display: flex; overflow: hidden;
}
.mapboxgl-ctrl-group.q-map-style-overlay button.q-map-style-overlay__button {
  width: auto; height: 29px; padding: 0 10px; border: 0; border-left: 1px solid #ddd; border-radius: 0;
  font: inherit; font-size: 13px; font-weight: 600; line-height: 29px; color: #333; background: #fff; cursor: pointer; white-space: nowrap;
}
.mapboxgl-ctrl-group.q-map-style-overlay button.q-map-style-overlay__button:first-child { border-left: 0; }
.mapboxgl-ctrl-group.q-map-style-overlay button.q-map-style-overlay__button:hover { background: #f2f2f2; }
.mapboxgl-ctrl-group.q-map-style-overlay button.q-map-style-overlay__button--on,
.mapboxgl-ctrl-group.q-map-style-overlay button.q-map-style-overlay__button--on:hover { color: #fff; background: var(--q-primary, #005ea5); }
.q-map-style-overlay__button:focus-visible { outline: 3px solid var(--q-map-focus, #ffdd00); outline-offset: -3px; }
.q-map-panel {
  position: absolute; z-index: 2; left: 12px; top: 12px; width: min(var(--q-map-panel-width, 320px), calc(100% - 24px)); max-height: calc(100% - 24px);
  display: flex; flex-direction: column; background: #fff; border-radius: 8px; box-shadow: 0 2px 10px rgba(0, 0, 0, 0.25); overflow: hidden;
}
.q-map-panel--phone { left: 12px; right: 12px; width: auto; }
.q-map-panel__head { display: flex; align-items: center; justify-content: space-between; gap: 8px; padding: 12px 12px 12px 16px; border-bottom: 1px solid rgba(0, 0, 0, 0.12); }
.q-map-panel__title { font-weight: 700; font-size: 17px; }
.q-map-panel__close { flex: 0 0 auto; width: 36px; height: 36px; display: grid; place-items: center; border: 0; border-radius: 50%; background: transparent; color: inherit; cursor: pointer; }
.q-map-panel__close:hover { background: rgba(0, 0, 0, 0.06); }
.q-map-panel__close:focus-visible, .q-map-panel__action:focus-visible { outline: 3px solid var(--q-map-focus, #ffdd00); outline-offset: 0; }
.q-map-panel__body { padding: 12px 16px; overflow-y: auto; display: flex; flex-direction: column; gap: 4px; }
.q-map-panel__tags { display: flex; flex-wrap: wrap; gap: 8px; padding-top: 8px; }
.q-map-panel__tag { display: inline-flex; align-items: center; gap: 4px; }
/* A plain pill when the host app has no status-tag / bg-<color>-container styles (zero specificity, so those win) */
:where(.q-map-panel__tag) { padding: 2px 10px; border-radius: 999px; font-size: 13px; font-weight: 700; background: #e1e2e8; color: #191c20; }
.q-map-panel__more { padding: 6px; text-align: center; font-size: 13px; font-weight: 600; border-top: 1px solid rgba(0, 0, 0, 0.12); box-shadow: 0 -8px 12px -6px rgba(0, 0, 0, 0.15); }
.q-map-panel__actions { padding: 12px 16px; border-top: 1px solid rgba(0, 0, 0, 0.12); }
.q-map-panel__action { width: 100%; min-height: 40px; border: 0; border-radius: 4px; font: inherit; font-weight: 600; cursor: pointer; box-shadow: 0 2px 0 rgba(0, 0, 0, 0.3); }
</style>
