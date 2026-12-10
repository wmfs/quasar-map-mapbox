<script>
import { throttle } from 'quasar'
import OsGridRef, { LatLon } from 'geodesy/osgridref.js'
import { v4 as uuidv4 } from 'uuid'
import findPosition from './find-position'
import { defineComponent, createApp, markRaw } from 'vue'

const locationColour = '#443DF6'
// Defaults for the colours below; each can be set with a prop
const DEFAULT_OUTLINE_COLOUR = '#ffffff'
const DEFAULT_POPUP_ACTION_COLOUR = '#00703c'
const DEFAULT_POPUP_ACTION_TEXT_COLOUR = '#ffffff'
const DEFAULT_POPUP_SECONDARY_TEXT_COLOUR = '#505a5f'
const DEFAULT_LABEL_MAX_LENGTH = 22
// Pin sizes in CSS pixels: a normal pin and a bigger one for the selected marker
const PIN_SIZE = { width: 20, height: 26 }
const SELECTED_PIN_SIZE = { width: 30, height: 40 }
// Hovered markers are drawn this much bigger
const HOVER_SCALE = 1.25
// A pin standing for several addresses at the same spot: a little bigger, with room for the count
const GROUP_PIN_SIZE = { width: 26, height: 34 }
// White centre of the pin (in the 30 x 40 drawing): bigger when it holds a count
const PIN_CENTRE = 5.5
// Vehicle marker: a rounded square with a fire engine in it, centred on the location
const VEHICLE_SIZE = { width: 26, height: 26 }
const GROUP_PIN_CENTRE = 9
// const prevLocationColour = '#6666D8'

export default {
  name: 'QMapCircle',
  props: [
    'data',
    'm',
    'format',
    'x',
    'y',
    'longitude',
    'latitude',
    'color',
    'id',
    'showMarker',
    'label',
    'locked',
    // 'dot' (default), 'pin': a small teardrop pin pointing at the location, or 'vehicle': a fire engine badge centred on it
    'shape',
    // Draw this marker as the selected one: a bigger pin, drawn on top of the other markers
    'selected',
    // Colour of the selected pin and its label. Defaults to color
    'selectedColor',
    // Short text shown next to the selected pin, e.g. "12 High Street" (trimmed if long)
    'selectedLabel',
    // Longest selectedLabel shown before it is trimmed with "…". Default 22
    'selectedLabelMaxLength',
    // Optional button in the popup, e.g. "Choose this address". Clicking it emits popupAction
    'popupActionLabel',
    // Short text always shown beside the (unselected) pin, e.g. "8 addresses"
    'markerLabel',
    // Text shown in a small tooltip while the pointer is over the marker, e.g. "Unit L11, Bullring Link"
    'hoverLabel',
    // Max width of the hover tooltip (CSS, default 260px)
    'tooltipMaxWidth',
    // Font stack for text drawn on the map (labels, counts), from the map style's fonts. Default ['Open Sans Semibold', 'Arial Unicode MS Bold']
    'labelFont',
    // Number of things at this spot (e.g. units in one building). Above 1 it is shown on the pin
    'count',
    // A list in the popup instead of label lines, one entry per thing at this spot:
    // [{ lines: ['Unit 1', 'High Street'], actionLabel: 'Choose this address' }]. Each button emits popupItemAction with { index }
    'popupItems',
    // Colours (hex): pin outline and centre, and the halo around the selected label
    'outlineColor',
    // Popup button background and text
    'popupActionColor',
    'popupActionTextColor',
    // Popup lines after the first
    'popupSecondaryTextColor'
  ],
  inject: {
    getMapInstance: 'getMapInstance',
    // From QMap with marker-panel: show the marker's details in the map's side panel instead of a popup
    openMarkerPanel: { default: null },
    markerPanelId: { default: () => () => null },
    // From QMap: where the selected marker is, for its recentre button
    setSelectedPoint: { default: null }
  },
  computed: {
    // This marker's details are open in the side panel: drawn as the selected marker
    panelOpen () {
      return !!this.openMarkerPanel && this.markerPanelId() === this.markerId
    },
    isSelected () {
      return !!this.selected || this.panelOpen
    }
  },
  data () {
    return {
      markerId: this.id || uuidv4(), // `${this._uid}`,
      markerColour: this.color || locationColour,
      position: findPosition(this),
      show: this.showMarker,
      showingPopup: false,
      hovered: false,
      ownerToken: null,
      listeners: [],
      popup: null,
      tooltip: null,
      countTextSize: undefined,
      marker: null,
      drawCount: 0
    }
  },
  watch: {
    longitude () {
      this.updateLatLon()
    },
    latitude () {
      this.updateLatLon()
    },
    x () {
      this.updateXY()
    },
    y () {
      this.updateXY()
    },
    showMarker () {
      const { map } = this.getMapInstance()
      if (map && map.getLayer(this.markerId)) {
        map.setLayoutProperty(this.markerId, 'visibility', this.showMarker ? 'visible' : 'none')
      }
    },
    selected () {
      this.drawMarker()
    },
    selectedLabel () {
      if (this.selected) this.drawMarker()
    },
    count () {
      this.drawMarker()
    },
    markerLabel () {
      this.drawMarker()
    },
    color () {
      this.markerColour = this.color || locationColour
      this.drawMarker()
    },
    selectedColor () {
      if (this.selected) this.drawMarker()
    },
    outlineColor () {
      this.drawMarker()
    },
    shape () {
      this.drawMarker()
    }
  },
  methods: {
    onLoad (mapboxgl, map) {
      // Listeners on this marker's layer, removed with the marker
      const on = (type, fn) => {
        map.on(type, this.markerId, fn)
        this.listeners.push(markRaw([type, fn]))
      }
      this.drawMarker()

      // focusAfterOpen: false - Mapbox's close button is aria-hidden, so focusing it
      // makes browsers warn "Blocked aria-hidden on an element because its descendant retained focus"
      const popup = new mapboxgl.Popup({ closeButton: true, closeOnMove: true, focusAfterOpen: false })
      this.popup = markRaw(popup)
      // Listening for @click makes the marker clickable (e.g. to choose a result)
      const clickable = !!(this.$.vnode.props && this.$.vnode.props.onClick)
      const canvas = map.getCanvasContainer()

      popup.on('close', () => {
        this.showingPopup = false
        this.$emit('popupClose', { id: this.markerId })
      })

      const addPopup = (e) => {
        if (this.showingPopup) {
          return
        }

        const popupId = `${this.markerId}-popup`
        // Empty lines (e.g. a missing address) are left out
        const label = (Array.isArray(this.label) ? this.label : [this.label])
          .filter(l => l !== null && l !== undefined && String(l).trim() !== '' && String(l).trim() !== 'null')

        popup
            .setLngLat(this.position)
            .setHTML(`<div id="${popupId}" class="q-map-popup"></div>`)
            .addTo(map)

        // Mapbox marks its close button aria-hidden but it can still take focus when clicked,
        // which makes browsers warn "Blocked aria-hidden on an element because its descendant retained focus".
        // It already has aria-label="Close popup", so let assistive technology see it.
        const closeButton = popup.getElement() && popup.getElement().querySelector('.mapboxgl-popup-close-button')
        if (closeButton) closeButton.removeAttribute('aria-hidden')

        let popupComponent
        const secondaryStyle = `color: ${hex(this.popupSecondaryTextColor, DEFAULT_POPUP_SECONDARY_TEXT_COLOUR)}; font-size: 13px;`
        const buttonStyle = 'margin-top: 8px; width: 100%; min-height: 36px; border: 0; border-radius: 4px; ' +
          `background: ${hex(this.popupActionColor, DEFAULT_POPUP_ACTION_COLOUR)}; color: ${hex(this.popupActionTextColor, DEFAULT_POPUP_ACTION_TEXT_COLOUR)}; font: inherit; font-weight: 600; ` +
          'cursor: pointer; box-shadow: 0 2px 0 rgba(0, 0, 0, 0.3);'

        const items = Array.isArray(this.popupItems) ? this.popupItems.filter(item => item && Array.isArray(item.lines)) : []

        if (items.length) {
          // Several things at one spot: a title, then each with its own button
          const onItem = index => {
            popup.remove()
            this.$emit('popupItemAction', { id: this.markerId, index })
          }
          popupComponent = defineComponent({
            template: `<div style="min-width: 200px; max-height: 280px; overflow-y: auto;">
              <div v-if="title" style="font-weight: 700; margin-bottom: 4px;">{{ title }}</div>
              <div v-for="(item, i) in items" :key="i" style="padding-top: 8px; margin-top: 8px; border-top: 1px solid rgba(0, 0, 0, 0.12);">
                <div v-for="(l, j) in item.lines.filter(l => l)" :key="j" :style="j === 0 ? 'font-weight: 600;' : secondaryStyle">{{ l }}</div>
                <button v-if="item.actionLabel" type="button" @click="onItem(i)" :style="buttonStyle" :aria-label="item.actionLabel + ': ' + item.lines[0]">{{ item.actionLabel }}</button>
              </div>
            </div>`,
            setup: () => ({ title: label[0] || '', items, onItem, secondaryStyle, buttonStyle })
          })
        } else if (this.popupActionLabel) {
          // Label lines are shown as text here, not compiled as a template
          const onAction = () => {
            popup.remove()
            this.$emit('popupAction', { id: this.markerId, longitude: this.position[0], latitude: this.position[1] })
          }
          popupComponent = defineComponent({
            template: `<div style="min-width: 160px;">
              <div v-for="(l, i) in lines" :key="i" :style="i === 0 ? 'font-weight: 700;' : secondaryStyle">{{ l }}</div>
              <button type="button" @click="onAction" :style="buttonStyle">{{ actionLabel }}</button>
            </div>`,
            setup: () => ({ lines: label, actionLabel: this.popupActionLabel, onAction, secondaryStyle, buttonStyle })
          })
        } else {
          // Same look as the popup with a button: first line bold, the rest muted
          let template = '<div style="min-width: 160px;">'
          template += label.map((l, i) => `<div style="${i === 0 ? 'font-weight: 700;' : secondaryStyle}">${l}</div>`).join('')
          template += '</div>'

          popupComponent = defineComponent({
            template,
            props: ['data', 'm']
          })
        }

        createApp(popupComponent).mount(document.getElementById(popupId))

        this.showingPopup = true
      }

      // Every marker's layers, to work out which is on top where markers overlap
      if (!map.__qMapMarkerLayers) map.__qMapMarkerLayers = new Set()
      map.__qMapMarkerLayers.add(this.markerId)
      map.__qMapMarkerLayers.add(`${this.markerId}-count`)

      if (!this.locked && !map.locked) {
        on('mouseenter', () => {
          canvas.style.cursor = 'grab'
        })
        on('mousedown', e => {
          if (!this.isTopMarker(map, e)) return
          e.preventDefault()
          canvas.style.cursor = 'grabbing'
          popup.remove()
          const onMove = e => this.onMove(e, map)
          map.on('mousemove', onMove)
          map.once('mouseup', e => this.onUp(e, map, onMove))
        })
      } else {
        on('mouseenter', () => {
          if (this.label || clickable) canvas.style.cursor = 'pointer'
        })
      }

      on('click', (e) => {
        // Overlapping markers: only the one drawn on top responds
        if (!this.isTopMarker(map, e)) return
        if (clickable) {
          this.$emit('click', { id: this.markerId, longitude: this.position[0], latitude: this.position[1] })
        }
        if (this.label) {
          if (this.openMarkerPanel) {
            this.openMarkerPanel({
              id: this.markerId,
              lines: (Array.isArray(this.label) ? this.label : [this.label])
                .filter(l => l !== null && l !== undefined && String(l).trim() !== '' && String(l).trim() !== 'null')
                .map(l => String(l)),
              actionLabel: this.popupActionLabel || null,
              actionColor: hex(this.popupActionColor, DEFAULT_POPUP_ACTION_COLOUR),
              actionTextColor: hex(this.popupActionTextColor, DEFAULT_POPUP_ACTION_TEXT_COLOUR),
              secondaryColor: hex(this.popupSecondaryTextColor, DEFAULT_POPUP_SECONDARY_TEXT_COLOUR),
              longitude: this.position[0],
              latitude: this.position[1],
              onAction: () => this.$emit('popupAction', { id: this.markerId, longitude: this.position[0], latitude: this.position[1] })
            })
          } else {
            addPopup(e)
          }
        }
      })

      on('mouseleave', () => {
        canvas.style.cursor = ''
      })

      // Hover tooltip: shown while the pointer is over the marker, never on touch
      // Wraps within 260px: first line bold, any others muted
      const tooltip = new mapboxgl.Popup({ closeButton: false, closeOnClick: false, offset: [0, -30], maxWidth: this.tooltipMaxWidth || '260px', className: 'q-map-tooltip' })
      this.tooltip = markRaw(tooltip)
      // One tooltip on the map at a time, for the marker drawn on top (selected markers are on top)
      on('mousemove', (e) => {
        if (!this.isTopMarker(map, e)) return tooltip.remove()
        if (tooltip.isOpen()) return
        const lines = (Array.isArray(this.hoverLabel) ? this.hoverLabel : [this.hoverLabel])
          .filter(l => l !== null && l !== undefined && String(l).trim() !== '')
        if (!lines.length || this.showingPopup) return
        if (map.__qMapTooltip && map.__qMapTooltip !== tooltip) map.__qMapTooltip.remove()
        map.__qMapTooltip = tooltip
        const box = document.createElement('div')
        box.style.cssText = 'font-size: 13px; line-height: 1.3; white-space: normal; overflow-wrap: anywhere;'
        lines.forEach((line, i) => {
          const row = document.createElement('div')
          row.style.cssText = i === 0
            ? 'font-weight: 600;'
            : `margin-top: 2px; color: ${hex(this.popupSecondaryTextColor, DEFAULT_POPUP_SECONDARY_TEXT_COLOUR)};`
          row.textContent = String(line)
          box.appendChild(row)
        })
        tooltip.setOffset(this.tooltipOffsets()).setLngLat(this.position).setDOMContent(box).addTo(map)
      })
      // The hovered marker grows a little, so it's clear which one the tooltip is for
      tooltip.on('open', () => { this.hovered = true; this.applyHover(map) })
      tooltip.on('close', () => { this.hovered = false; this.applyHover(map) })
      on('mouseleave', () => tooltip.remove())
      on('click', () => tooltip.remove())
    },
    // Tooltip clear of the (hovered) marker on whichever side Mapbox puts it: above it normally,
    // below or beside it near the edge of the map, so it never covers the marker the pointer is on
    tooltipOffsets () {
      const gap = 6
      let size
      if (this.isSelected) size = SELECTED_PIN_SIZE
      else if (this.shape === 'pin') size = Number(this.count) > 1 ? GROUP_PIN_SIZE : PIN_SIZE
      else if (this.shape === 'vehicle') size = { ...VEHICLE_SIZE, dot: true }
      else size = { width: 22, height: 22, dot: true }
      const w = (size.width * HOVER_SCALE) / 2 + gap
      // Pins stand on their tip, so their head is above the point; dots are centred on it
      const above = size.dot ? -(size.height * HOVER_SCALE) / 2 - gap : -size.height * HOVER_SCALE - gap
      const below = size.dot ? (size.height * HOVER_SCALE) / 2 + gap : gap
      const middle = size.dot ? 0 : -(size.height * HOVER_SCALE) / 2
      return {
        bottom: [0, above],
        top: [0, below],
        left: [w, middle],
        right: [-w, middle],
        'bottom-left': [w, above],
        'bottom-right': [-w, above],
        'top-left': [w, below],
        'top-right': [-w, below]
      }
    },
    // Whether this marker is the top one under the pointer, so overlapping markers
    // don't all show tooltips or all respond to one click
    // Hovered: on top, pins 25% bigger (growing up from the tip, count number kept in the head), dots bigger with a stronger halo
    applyHover (map) {
      try {
        this.drawHover(map)
      } catch (err) {
        // The map or marker may be going away
      }
    },
    drawHover (map) {
      const id = this.markerId
      const layer = map && map.style && map.getLayer(id)
      if (!layer) return
      const scale = this.hovered ? HOVER_SCALE : 1
      const countId = `${id}-count`
      // Hovered: drawn above every other marker. Afterwards: selected markers back on top
      if (this.hovered) {
        map.moveLayer(id)
        if (map.getLayer(countId)) map.moveLayer(countId)
      } else {
        (map._qMapSelectedMarkers || new Set()).forEach(selectedId => {
          if (map.getLayer(selectedId)) map.moveLayer(selectedId)
          if (map.getLayer(`${selectedId}-count`)) map.moveLayer(`${selectedId}-count`)
        })
      }
      if (layer.type === 'circle') {
        map.setPaintProperty(id, 'circle-radius', 6 * scale)
        map.setPaintProperty(id, 'circle-stroke-opacity', this.hovered ? 0.8 : 0.5)
        return
      }
      map.setLayoutProperty(id, 'icon-size', scale)
      if (map.getLayer(countId)) {
        if (this.countTextSize === undefined) this.countTextSize = map.getLayoutProperty(countId, 'text-size')
        map.setLayoutProperty(countId, 'text-size', this.countTextSize * scale)
      }
    },
    isTopMarker (map, e) {
      const layers = map.__qMapMarkerLayers
      if (!layers || !e || !e.point) return true
      const ids = [...layers].filter(l => map.getLayer(l))
      if (!ids.length) return true
      const top = map.queryRenderedFeatures(e.point, { layers: ids })[0]
      return !top || top.layer.id === this.markerId || top.layer.id === `${this.markerId}-count`
    },
    onMove (e, map) {
      map.getCanvasContainer().style.cursor = 'grabbing'
      const { lat, lng } = e.lngLat
      throttle(() => {
        if (this.format === 'OSGridRef') {
          const grid = new LatLon(lat, lng).toOsGrid()
          this.$emit('x', grid.easting)
          this.$emit('y', grid.northing)
        } else {
          this.$emit('longitude', lng)
          this.$emit('latitude', lat)
        }
      }, 600)()
      map.getSource(this.markerId).setData(makeSource([lng, lat]).data)
    },
    onUp (e, map, onMove) {
      map.getCanvasContainer().style.cursor = ''
      map.off('mousemove', onMove)
    },
    updateXY () {
      const gridref = new OsGridRef(this.x, this.y)
      const pWgs84 = gridref.toLatLon()
      this.position = [pWgs84._lon, pWgs84._lat]
      this.moveMarker()
    },
    updateLatLon () {
      this.position = [this.longitude, this.latitude]
      this.moveMarker()
    },
    fontStack (fallback) {
      if (Array.isArray(this.labelFont) && this.labelFont.length) return this.labelFont
      if (typeof this.labelFont === 'string' && this.labelFont.trim()) return [this.labelFont.trim()]
      return fallback
    },
    moveMarker () {
      const { map } = this.getMapInstance()
      const source = map && map.getSource(this.markerId)
      if (source) source.setData(makeSource(this.position).data)
    },
    // (Re)draws the marker as a dot or pin, or a bigger labelled pin when selected.
    // Pin images load asynchronously, so a later draw (e.g. deselected meanwhile) wins over an earlier one still waiting.
    drawMarker () {
      const { map } = this.getMapInstance()
      if (!map) return
      const id = this.markerId
      const draw = ++this.drawCount
      const visibility = this.showMarker ? 'visible' : 'none'
      const outline = hex(this.outlineColor, DEFAULT_OUTLINE_COLOUR)
      const selectedIds = map._qMapSelectedMarkers || (map._qMapSelectedMarkers = new Set())

      // This marker owns its layers (see beforeUnmount)
      if (!this.ownerToken) this.ownerToken = markRaw({})
      ;(map._qMapOwners || (map._qMapOwners = {}))[id] = this.ownerToken
      const selected = this.isSelected
      if (selected) selectedIds.add(id)
      else selectedIds.delete(id)
      // Only markers set as selected (not ones with the panel open) are where "recentre" goes back to
      if (this.setSelectedPoint) this.setSelectedPoint(id, this.selected ? this.position : null)

      const countId = `${id}-count`
      const count = Number.isInteger(Number(this.count)) && Number(this.count) > 1 ? Number(this.count) : 0
      const grouped = count > 0 && (selected || this.shape === 'pin')

      if (map.getLayer(countId)) map.removeLayer(countId)
      if (map.getLayer(id)) map.removeLayer(id)
      if (!map.getSource(id)) map.addSource(id, makeSource(this.position))

      // The count sits in the pin's white centre, in the pin's colour
      const countLayer = (colour, size) => ({
        id: countId,
        type: 'symbol',
        source: id,
        layout: {
          visibility,
          'text-field': count > 99 ? '99+' : String(count),
          'text-font': this.fontStack(['Open Sans Bold', 'Arial Unicode MS Bold']),
          'text-size': size.height >= SELECTED_PIN_SIZE.height ? 12 : 11,
          'text-anchor': 'center',
          // Centre of the head is 25/40 of the pin's height above its tip
          'text-offset': [0, -(size.height * 0.625) / (size.height >= SELECTED_PIN_SIZE.height ? 12 : 11)],
          'text-allow-overlap': true,
          'text-ignore-placement': true
        },
        paint: { 'text-color': colour }
      })

      const addLayer = (layer, extra) => {
        if (draw !== this.drawCount || !map.getSource(id)) return
        if (map.getLayer(countId)) map.removeLayer(countId)
        if (map.getLayer(id)) map.removeLayer(id)
        map.addLayer(layer)
        if (extra) map.addLayer(extra)
        this.countTextSize = undefined
        if (this.hovered) this.applyHover(map)
        // Keep selected markers on top of the rest
        selectedIds.forEach(selectedId => {
          if (selectedId === id) return
          if (map.getLayer(selectedId)) map.moveLayer(selectedId)
          if (map.getLayer(`${selectedId}-count`)) map.moveLayer(`${selectedId}-count`)
        })
      }

      if (selected) {
        const colour = this.selectedColor || this.markerColour
        const label = trimLabel(this.selectedLabel || (this.panelOpen ? this.label : ''), this.selectedLabelMaxLength)
        addPinImage(map, colour, outline, SELECTED_PIN_SIZE, grouped ? GROUP_PIN_CENTRE : PIN_CENTRE).then(image => addLayer({
          id,
          type: 'symbol',
          source: id,
          layout: {
            visibility,
            'icon-image': image,
            'icon-anchor': 'bottom',
            'icon-allow-overlap': true,
            'icon-ignore-placement': true,
            'text-field': label,
            'text-font': this.fontStack(['Open Sans Semibold', 'Arial Unicode MS Bold']),
            'text-size': 14,
            'text-anchor': 'left',
            'text-offset': [1.1, -1.9],
            'text-allow-overlap': true,
            'text-ignore-placement': true
          },
          paint: {
            'text-color': colour,
            // White halo keeps the text readable on street and satellite tiles
            'text-halo-color': outline,
            'text-halo-width': 2
          }
        }, grouped ? countLayer(colour, SELECTED_PIN_SIZE) : null))
      } else if (this.shape === 'vehicle') {
        addVehicleImage(map, this.markerColour, outline, VEHICLE_SIZE).then(image => addLayer({
          id,
          type: 'symbol',
          source: id,
          layout: {
            visibility,
            'icon-image': image,
            'icon-anchor': 'center',
            'icon-allow-overlap': true,
            'icon-ignore-placement': true
          }
        }))
      } else if (this.shape === 'pin') {
        const size = grouped ? GROUP_PIN_SIZE : PIN_SIZE
        const text = typeof this.markerLabel === 'string' ? this.markerLabel.trim() : ''
        addPinImage(map, this.markerColour, outline, size, grouped ? GROUP_PIN_CENTRE : PIN_CENTRE).then(image => addLayer({
          id,
          type: 'symbol',
          source: id,
          layout: {
            visibility,
            'icon-image': image,
            'icon-anchor': 'bottom',
            'icon-allow-overlap': true,
            'icon-ignore-placement': true,
            ...(text
              ? {
                  'text-field': text,
                  'text-font': this.fontStack(['Open Sans Semibold', 'Arial Unicode MS Bold']),
                  'text-size': 13,
                  'text-anchor': 'left',
                  'text-offset': [0.9, -1.3],
                  'text-allow-overlap': true,
                  'text-ignore-placement': true
                }
              : {})
          },
          paint: text ? { 'text-color': this.markerColour, 'text-halo-color': outline, 'text-halo-width': 2 } : {}
        }, grouped ? countLayer(this.markerColour, size) : null))
      } else {
        addLayer({
          id,
          type: 'circle',
          source: id,
          filter: ['==', '$type', 'Point'],
          layout: { visibility },
          paint: {
            'circle-radius': 6,
            'circle-color': this.markerColour,
            'circle-stroke-width': 5,
            'circle-stroke-color': this.markerColour,
            'circle-stroke-opacity': 0.5
          }
        })
      }
    }
  },
  mounted () {
    const { map, mapboxgl } = this.getMapInstance()
    this.onLoad(mapboxgl, map)
    this.$watch(() => this.panelOpen, () => this.drawMarker())
    // Keep the recentre point up to date when a selected marker moves
    this.$watch(() => this.position, () => {
      if (this.setSelectedPoint) this.setSelectedPoint(this.markerId, this.selected ? this.position : null)
    })
  },
  beforeUnmount () {
    // Take the marker off the map (e.g. when markers are regrouped as the map zooms).
    // Never let clean-up break the page: the map may already be gone
    try {
      if (this.setSelectedPoint) this.setSelectedPoint(this.markerId, null)
      if (this.tooltip) this.tooltip.remove()
      if (this.popup) this.popup.remove()
      const { map } = this.getMapInstance()
      if (!map || !map.style) return
      this.drawCount++
      for (const [type, fn] of this.listeners) map.off(type, this.markerId, fn)
      this.listeners = []
      const id = this.markerId
      // Another marker with the same id may have taken over its layers: leave them alone
      if (map._qMapOwners && map._qMapOwners[id] !== this.ownerToken) return
      if (map._qMapOwners) delete map._qMapOwners[id]
      if (map._qMapSelectedMarkers) map._qMapSelectedMarkers.delete(id)
      if (map.__qMapMarkerLayers) {
        map.__qMapMarkerLayers.delete(id)
        map.__qMapMarkerLayers.delete(`${id}-count`)
      }
      if (map.getLayer(`${id}-count`)) map.removeLayer(`${id}-count`)
      if (map.getLayer(id)) map.removeLayer(id)
      if (map.getSource(id)) map.removeSource(id)
    } catch (err) {
      console.log('QMapCircle: could not remove marker', this.markerId, err)
    }
  },

  render () {
    return null
  }
}

function makeSource (centre) {
  return {
    type: 'geojson',
    data: {
      type: 'FeatureCollection',
      features: [{
        type: 'Feature',
        geometry: {
          type: 'Point',
          coordinates: centre
        }
      }]
    }
  }
}

// Hex colours only, as they go into styles and the pin image
function hex (value, fallback) {
  return typeof value === 'string' && /^#([0-9a-f]{3}|[0-9a-f]{6})$/i.test(value.trim()) ? value.trim() : fallback
}

// Short label for the selected pin: the first part of an address ("12 High Street, Town, B1 1AA" -> "12 High Street"),
// trimmed with "…" if still too long
function trimLabel (label, maxLength) {
  const max = Number.isInteger(maxLength) && maxLength > 1 ? maxLength : DEFAULT_LABEL_MAX_LENGTH
  const text = shortAddress((Array.isArray(label) ? label[0] : label || '').toString().trim())
  return text.length > max ? text.slice(0, max - 1).trimEnd() + '…' : text
}

// A short first part such as "8" or "Flat 2" is kept with the next one
function shortAddress (text) {
  const parts = text.split(',').map(p => p.trim()).filter(p => p)
  if (parts.length < 2) return text
  const take = parts.length > 2 && (parts[0].length <= 4 || /^(flat|unit|apartment|room)\b/i.test(parts[0])) ? 2 : 1
  return parts.slice(0, take).join(', ')
}

// Teardrop pin in the given colour with a white outline and centre, pointing at the location.
// Drawn at 2x so it stays sharp on high-density screens.
function addPinImage (map, colour, outline, size, centre = PIN_CENTRE) {
  const name = `q-map-pin-${colour}-${outline}-${size.width}x${size.height}-${centre}`
  if (map.hasImage(name)) return Promise.resolve(name)
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="${size.width * 2}" height="${size.height * 2}" viewBox="0 0 30 40">
    <path d="M15 1.5C7.5 1.5 1.5 7.4 1.5 14.8c0 9.9 13.5 23.7 13.5 23.7s13.5-13.8 13.5-23.7C28.5 7.4 22.5 1.5 15 1.5z"
      fill="${colour}" stroke="${outline}" stroke-width="2.5"/>
    <circle cx="15" cy="15" r="${centre}" fill="${outline}"/>
  </svg>`
  return new Promise((resolve, reject) => {
    const img = new Image(size.width * 2, size.height * 2)
    img.onload = () => {
      if (!map.hasImage(name)) map.addImage(name, img, { pixelRatio: 2 })
      resolve(name)
    }
    img.onerror = reject
    img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg)
  })
}

// Fire engine in the outline colour on a rounded square in the given colour.
// Drawn at 2x so it stays sharp on high-density screens.
function addVehicleImage (map, colour, outline, size) {
  const name = `q-map-vehicle-${colour}-${outline}-${size.width}x${size.height}`
  if (map.hasImage(name)) return Promise.resolve(name)
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="${size.width * 2}" height="${size.height * 2}" viewBox="0 0 30 30">
    <rect x="1.5" y="1.5" width="27" height="27" rx="6" fill="${colour}" stroke="${outline}" stroke-width="2.5"/>
    <rect x="5" y="9" width="12" height="1.6" fill="${outline}"/>
    <rect x="5" y="12" width="13" height="8" fill="${outline}"/>
    <path d="M18 13.5h4l3 3.5v3h-7z" fill="${outline}"/>
    <path d="M19.2 14.6h2.3l1.9 2.2h-4.2z" fill="${colour}"/>
    <circle cx="9" cy="21" r="2.4" fill="${outline}" stroke="${colour}" stroke-width="1.2"/>
    <circle cx="21" cy="21" r="2.4" fill="${outline}" stroke="${colour}" stroke-width="1.2"/>
  </svg>`
  return new Promise((resolve, reject) => {
    const img = new Image(size.width * 2, size.height * 2)
    img.onload = () => {
      if (!map.hasImage(name)) map.addImage(name, img, { pixelRatio: 2 })
      resolve(name)
    }
    img.onerror = reject
    img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg)
  })
}
</script>
