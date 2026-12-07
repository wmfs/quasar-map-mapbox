<template>
  <q-card class="q-mb-md bg-transparent" flat>
    <q-card-section class="q-pa-none">
      <div :style="`position: relative; padding: 0px; height: ${mapHeight};`">
        <div :id="containerId" style="top: 0; bottom: 0; height: 100%; width: 100%; border-radius: 4px; box-shadow: 0 1px 5px rgba(0 0 0 / 20%), 0 2px 2px rgb(0 0 0 / 14%), 0 3px 1px -2px rgb(0 0 0 / 12%);"></div>
        <slot v-if="mapboxgl && map"></slot>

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

    <q-card-actions align="around">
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
    // Starting zoom (default 16), zoom when flying to a point (default 15), and when centred on the user's location (default 9)
    'zoom',
    'flyToZoom',
    'geolocationZoom',
    // Map height (CSS). Default 50vh, or 300px on small screens
    'height',
    // marker-panel width in px (default 320), focus outline colour (default #ffdd00)
    'panelWidth',
    'focusColor',
    // Wording: { close, scrollForMore, details }
    'text',
    // Show a clicked marker's details in a panel over the left of the map (moving the map so the marker stays in view),
    // instead of a popup next to the marker
    'markerPanel'
  ],
  provide () {
    return {
      getMapInstance: () => ({ map: this.map, mapboxgl: this.mapboxgl }),
      openMarkerPanel: this.markerPanel ? content => this.openPanel(content) : null,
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
    styleOptions () {
      const list = Array.isArray(this.mapStyles) ? this.mapStyles.filter(o => o && o.value && o.style) : []
      return list.length ? list : DEFAULT_STYLES
    },
    modeOptions () {
      return this.styleOptions.map(o => ({ label: o.label || o.value, value: o.value }))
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
      panelMore: false
    }
  },
  watch: {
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
      this.panel = null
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
      map.locked = this.locked
      map.on('load', () => {
        this.map = map
      })
    },
    destroyMap () {
      if (!this.map) {
        return
      }

      if (this.navigationControl) {
        this.map.removeControl(this.navigationControl)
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
    this.destroyMap()
  }
}

const DEFAULT_STYLES = [
  { value: 'streets', label: 'Streets', style: 'mapbox://styles/mapbox/streets-v11' },
  { value: 'satellite', label: 'Satellite', style: 'mapbox://styles/mapbox/satellite-streets-v10' },
  { value: '3d', label: '3D Buildings', style: 'mapbox://styles/mapbox/light-v9', pitch: 45, bearing: -17.6 }
]

const DEFAULT_TEXT = { close: 'Close', scrollForMore: 'Scroll for more', details: 'Details' }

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
.q-map-panel__more { padding: 6px; text-align: center; font-size: 13px; font-weight: 600; border-top: 1px solid rgba(0, 0, 0, 0.12); box-shadow: 0 -8px 12px -6px rgba(0, 0, 0, 0.15); }
.q-map-panel__actions { padding: 12px 16px; border-top: 1px solid rgba(0, 0, 0, 0.12); }
.q-map-panel__action { width: 100%; min-height: 40px; border: 0; border-radius: 4px; font: inherit; font-weight: 600; cursor: pointer; box-shadow: 0 2px 0 rgba(0, 0, 0, 0.3); }
</style>
