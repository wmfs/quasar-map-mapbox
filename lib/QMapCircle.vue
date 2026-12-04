<script>
import { throttle } from 'quasar'
import OsGridRef, { LatLon } from 'geodesy/osgridref.js'
import { v4 as uuidv4 } from 'uuid'
import findPosition from './find-position'
import { defineComponent, createApp } from 'vue'

// GOV.UK blue. Every marker is a solid dot with a white ring, so it shows up on both street and satellite tiles.
// The selected marker becomes a red pin with a short label: a different shape, size and text, not just colour (WCAG 1.4.1).
const locationColour = '#1d70b8'
const selectedColour = '#d4351c' // GOV.UK red
const LABEL_MAX_LENGTH = 22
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
    // Draw this marker as the selected one: a red pin on top of the other markers
    'selected',
    // Short text shown next to the selected pin, e.g. "73 Churchill Road" (trimmed if long)
    'selectedLabel',
    // Optional button in the popup, e.g. "Choose this address". Clicking it emits popupAction
    'popupActionLabel'
  ],
  inject: ['getMapInstance'],
  data () {
    return {
      markerId: this.id || uuidv4(), // `${this._uid}`,
      markerColour: this.color || locationColour,
      position: findPosition(this),
      show: this.showMarker,
      showingPopup: false,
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
    }
  },
  methods: {
    onLoad (mapboxgl, map) {
      this.drawMarker()

      // focusAfterOpen: false - Mapbox's close button is aria-hidden, so focusing it
      // makes browsers warn "Blocked aria-hidden on an element because its descendant retained focus"
      const popup = new mapboxgl.Popup({ closeButton: true, closeOnMove: true, focusAfterOpen: false })
      // Listening for @click makes the marker clickable (e.g. to choose a result)
      const clickable = !!(this.$.vnode.props && this.$.vnode.props.onClick)
      const canvas = map.getCanvasContainer()

      popup.on('close', () => {
        this.showingPopup = false
      })

      const addPopup = (e) => {
        if (this.showingPopup) {
          return
        }

        const popupId = `${this.markerId}-popup`
        const label = Array.isArray(this.label) ? this.label : [this.label]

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

        if (this.popupActionLabel) {
          // Label lines are shown as text here, not compiled as a template
          const onAction = () => {
            popup.remove()
            this.$emit('popupAction', { id: this.markerId, longitude: this.position[0], latitude: this.position[1] })
          }
          popupComponent = defineComponent({
            template: `<div style="min-width: 160px;">
              <div v-for="(l, i) in lines" :key="i" :style="i === 0 ? 'font-weight: 700;' : 'color: #505a5f; font-size: 13px;'">{{ l }}</div>
              <button type="button" @click="onAction" style="margin-top: 8px; width: 100%; min-height: 36px; border: 0; border-radius: 4px; background: #00703c; color: #fff; font: inherit; font-weight: 600; cursor: pointer; box-shadow: 0 2px 0 #005a30;">{{ actionLabel }}</button>
            </div>`,
            setup: () => ({ lines: label.filter(l => l), actionLabel: this.popupActionLabel, onAction })
          })
        } else {
          let template = '<div>'
          template += label.map(l => `<div>${l}</div>`).join('')
          template += '</div>'

          popupComponent = defineComponent({
            template,
            props: ['data', 'm']
          })
        }

        createApp(popupComponent).mount(document.getElementById(popupId))

        this.showingPopup = true
      }

      if (!this.locked && !map.locked) {
        map.on('mouseenter', this.markerId, () => {
          canvas.style.cursor = 'grab'
        })
        map.on('mousedown', this.markerId, e => {
          e.preventDefault()
          canvas.style.cursor = 'grabbing'
          popup.remove()
          const onMove = e => this.onMove(e, map)
          map.on('mousemove', onMove)
          map.once('mouseup', e => this.onUp(e, map, onMove))
        })
      } else {
        map.on('mouseenter', this.markerId, () => {
          if (this.label || clickable) canvas.style.cursor = 'pointer'
        })
      }

      map.on('click', this.markerId, (e) => {
        if (clickable) {
          this.$emit('click', { id: this.markerId, longitude: this.position[0], latitude: this.position[1] })
        }
        if (this.label) {
          addPopup(e)
        }
      })

      map.on('mouseleave', this.markerId, () => {
        canvas.style.cursor = ''
      })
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
    moveMarker () {
      const { map } = this.getMapInstance()
      const source = map && map.getSource(this.markerId)
      if (source) source.setData(makeSource(this.position).data)
    },
    // (Re)draws the marker: a dot, or a pin when selected. The pin image loads asynchronously,
    // so a later draw (e.g. deselected meanwhile) wins over an earlier one still waiting.
    drawMarker () {
      const { map } = this.getMapInstance()
      if (!map) return
      const id = this.markerId
      const draw = ++this.drawCount
      const visibility = this.showMarker ? 'visible' : 'none'

      if (map.getLayer(id)) map.removeLayer(id)
      if (!map.getSource(id)) map.addSource(id, makeSource(this.position))

      const addLayer = layer => {
        if (draw !== this.drawCount || !map.getSource(id)) return
        if (map.getLayer(id)) map.removeLayer(id)
        map.addLayer(layer)
      }

      if (this.selected) {
        // Added once the image is ready, so it lands on top of the other markers
        const label = trimLabel(this.selectedLabel)
        addPinImage(map, selectedColour).then(image => addLayer({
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
            'text-font': ['Open Sans Semibold', 'Arial Unicode MS Bold'],
            'text-size': 14,
            'text-anchor': 'left',
            'text-offset': [1.1, -1.9],
            'text-allow-overlap': true,
            'text-ignore-placement': true
          },
          paint: {
            'text-color': selectedColour,
            // White halo keeps the text readable on street and satellite tiles
            'text-halo-color': '#ffffff',
            'text-halo-width': 2
          }
        }))
      } else {
        addLayer({
          id,
          type: 'circle',
          source: id,
          filter: ['==', '$type', 'Point'],
          layout: { visibility },
          paint: {
            'circle-radius': 8,
            'circle-color': this.markerColour,
            'circle-stroke-width': 2,
            'circle-stroke-color': '#ffffff'
          }
        })
      }
    }
  },
  mounted () {
    const { map, mapboxgl } = this.getMapInstance()
    this.onLoad(mapboxgl, map)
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

function trimLabel (label) {
  const text = (Array.isArray(label) ? label[0] : label || '').toString().trim()
  return text.length > LABEL_MAX_LENGTH ? text.slice(0, LABEL_MAX_LENGTH - 1).trimEnd() + '…' : text
}

// Teardrop pin in the given colour with a white outline and centre, pointing at the location.
// Drawn at 2x so it stays sharp on high-density screens.
function addPinImage (map, colour) {
  const name = `q-map-pin-${colour}`
  if (map.hasImage(name)) return Promise.resolve(name)
  const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="60" height="80" viewBox="0 0 30 40">
    <path d="M15 1.5C7.5 1.5 1.5 7.4 1.5 14.8c0 9.9 13.5 23.7 13.5 23.7s13.5-13.8 13.5-23.7C28.5 7.4 22.5 1.5 15 1.5z"
      fill="${colour}" stroke="#ffffff" stroke-width="2.5"/>
    <circle cx="15" cy="15" r="5.5" fill="#ffffff"/>
  </svg>`
  return new Promise((resolve, reject) => {
    const img = new Image(60, 80)
    img.onload = () => {
      if (!map.hasImage(name)) map.addImage(name, img, { pixelRatio: 2 })
      resolve(name)
    }
    img.onerror = reject
    img.src = 'data:image/svg+xml;charset=utf-8,' + encodeURIComponent(svg)
  })
}
</script>
