<template>
  <div class="timeline-editor w-full">
    <!-- Hidden audio element for preview playback -->
    <audio ref="previewAudio" style="display: none;"></audio>
    
    <!-- Current Position Indicator -->
    <div class="flex justify-center mb-3">
      <div class="flex items-center gap-2 text-xs text-blue-400">
        <span class="material-symbols text-base">play_circle</span>
        <span>Current: {{ formatTime(playhead) }}</span>
      </div>
    </div>

    <!-- Timeline Track -->
    <div class="relative w-full mb-6">
      <div 
        ref="timelineTrack"
        class="relative h-20 bg-gray-900 rounded-lg cursor-crosshair"
        @mousedown="handleTrackClick"
      >
        <!-- Time markers -->
        <div class="absolute inset-0 pointer-events-none overflow-hidden rounded-lg">
          <div
            v-for="marker in timeMarkers"
            :key="marker.time"
            class="absolute top-0 bottom-0"
            :style="{ left: marker.position + '%' }"
          >
            <div 
              class="h-full"
              :class="marker.major ? 'w-0.5 bg-gray-500' : 'w-px bg-gray-600'"
            ></div>
            <span 
              v-if="marker.major" 
              class="absolute top-full mt-1 text-xs text-gray-400 -translate-x-1/2"
              style="white-space: nowrap;"
            >
              {{ formatTime(marker.time) }}
            </span>
          </div>
        </div>

        <!-- Playhead (current position) -->
        <div 
          v-if="playheadPercent >= 0 && playheadPercent <= 100"
          class="absolute top-0 bottom-0 w-0.5 bg-blue-400 z-10 pointer-events-none"
          :style="{ left: playheadPercent + '%' }"
        >
          <div class="absolute -top-1.5 left-1/2 -translate-x-1/2 w-3 h-3 rounded-full bg-blue-400"></div>
        </div>

        <!-- Selected Range Highlight -->
        <div
          class="absolute top-0 bottom-0 z-5 cursor-move"
          style="background-color: rgba(59, 130, 246, 0.15);"
          :style="{ 
            left: startPercent + '%',
            width: (endPercent - startPercent) + '%'
          }"
          @mousedown="startRangeDrag"
          @touchstart="startRangeDrag"
        ></div>

        <!-- Preview Progress Fill -->
        <div
          v-if="previewIsPlaying && previewProgressFillPercent > 0"
          class="absolute top-0 bottom-0 z-6 pointer-events-none"
          style="background-color: rgba(34, 197, 94, 0.3);"
          :style="{ 
            left: startPercent + '%',
            width: previewProgressFillPercent + '%'
          }"
        ></div>

        <!-- Start Handle -->
        <div
          ref="startHandle"
          class="absolute top-0 bottom-0 w-1 bg-white cursor-ew-resize z-20 hover:bg-gray-200 transition-colors"
          :style="{ left: startPercent + '%' }"
          @mousedown="startDrag('start', $event)"
          @touchstart="startDrag('start', $event)"
        >
          <div class="absolute -top-8 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-800 rounded text-xs text-white whitespace-nowrap pointer-events-none">
            {{ formatTime(startTime) }}
          </div>
        </div>

        <!-- End Handle -->
        <div
          ref="endHandle"
          class="absolute top-0 bottom-0 w-1 bg-white cursor-ew-resize z-20 hover:bg-gray-200 transition-colors"
          :style="{ left: endPercent + '%' }"
          @mousedown="startDrag('end', $event)"
          @touchstart="startDrag('end', $event)"
        >
          <div class="absolute -top-8 left-1/2 -translate-x-1/2 px-2 py-1 bg-gray-800 rounded text-xs text-white whitespace-nowrap pointer-events-none">
            {{ formatTime(endTime) }}
          </div>
        </div>
      </div>

      <!-- Timeline bounds labels -->
      <div class="flex justify-between text-xs text-gray-500 mt-1 px-1">
        <span>{{ formatTime(visibleStart) }}</span>
        <span>{{ formatTime(visibleEnd) }}</span>
      </div>
    </div>

    <!-- Play/Stop Button -->
    <div class="flex flex-col items-center">
      <button 
        type="button"
        class="w-16 h-16 rounded-full flex items-center justify-center transition-all shadow-lg mb-2 hover:scale-105"
        :class="previewIsPlaying ? 'bg-red-500 hover:bg-red-600' : 'bg-blue-500 hover:bg-blue-600'"
        @click="togglePreviewPlayback"
        :aria-label="previewIsPlaying ? 'Stop clip' : 'Play clip segment'"
      >
        <span class="material-symbols text-white text-3xl">{{ previewIsPlaying ? 'stop' : 'play_arrow' }}</span>
      </button>
      <span class="text-sm text-gray-400">{{ previewIsPlaying ? 'Stop' : 'Play Clip' }}</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'Timeline',
  props: {
    duration: { type: Number, required: true },
    playhead: { type: Number, required: true },
    audioTracks: {
      type: Array,
      default: () => []
    },
    startTime: { type: Number, required: true },
    endTime: { type: Number, required: true }
  },
  data() {
    return {
      dragging: null,
      dragStartX: 0,
      dragStartValue: 0,
      dragStartEndValue: 0,
      dragStartVisibleStart: 0,
      dragStartVisibleEnd: 0,
      visibleStart: 0,
      visibleEnd: 100,
      edgeScrollInterval: null,
      initialized: false,
      previewIsPlaying: false,
      previewCurrentTime: 0,
      previewCurrentTrack: null
    }
  },
  computed: {
    visibleDuration() {
      return this.visibleEnd - this.visibleStart
    },
    selectionDuration() {
      return this.endTime - this.startTime
    },
    playheadPercent() {
      return this.timeToPercent(this.playhead)
    },
    startPercent() {
      return this.timeToPercent(this.startTime)
    },
    endPercent() {
      return this.timeToPercent(this.endTime)
    },
    timeMarkers() {
      const { minorInterval, majorInterval } = this.getMarkerIntervals()
      const markers = []
      const firstMarker = Math.ceil(this.visibleStart / minorInterval) * minorInterval
      
      for (let time = firstMarker; time <= this.visibleEnd; time += minorInterval) {
        markers.push({
          time,
          position: this.timeToPercent(time),
          major: Math.abs(time % majorInterval) < 0.001
        })
      }
      
      return markers
    },
    useHourFormat() {
      return this.duration >= 3600
    },
    previewProgressFillPercent() {
      if (!this.previewIsPlaying || !this.previewCurrentTrack) return 0
      
      const globalTime = this.previewCurrentTrack.startOffset + this.previewCurrentTime
      const progress = (globalTime - this.startTime) / this.selectionDuration
      const clampedProgress = Math.max(0, Math.min(1, progress))
      
      return clampedProgress * (this.endPercent - this.startPercent)
    }
  },
  watch: {
    startTime() {
      if (!this.dragging) this.adjustVisibleRange()
    },
    endTime() {
      if (!this.dragging) this.adjustVisibleRange()
    }
  },
  mounted() {
    this.initializeVisibleRange()
  },
  methods: {
    // ============ COORDINATE/TIME CONVERSION HELPERS ============
    
    timeToPercent(time) {
      if (time < this.visibleStart || time > this.visibleEnd) return -1
      return ((time - this.visibleStart) / this.visibleDuration) * 100
    },
    
    percentToTime(percent) {
      return this.visibleStart + (percent / 100) * this.visibleDuration
    },
    
    clientXToPercent(clientX) {
      const track = this.$refs.timelineTrack
      if (!track) return 0
      
      const rect = track.getBoundingClientRect()
      const x = clientX - rect.left
      return (x / rect.width) * 100
    },
    
    clientXToTime(clientX) {
      return this.percentToTime(this.clientXToPercent(clientX))
    },
    
    // ============ TIME FORMATTING ============
    
    formatTime(sec) {
      const totalSeconds = Math.floor(sec)
      const hours = Math.floor(totalSeconds / 3600)
      const minutes = Math.floor((totalSeconds % 3600) / 60)
      const seconds = totalSeconds % 60

      if (this.useHourFormat) {
        return `${hours}:${String(minutes).padStart(2, '0')}:${String(seconds).padStart(2, '0')}`
      }
      return `${minutes}:${String(seconds).padStart(2, '0')}`
    },
    
    // ============ TIME MARKERS ============
    
    getMarkerIntervals() {
      const dur = this.visibleDuration
      
      if (dur <= 5) return { minorInterval: 0.25, majorInterval: 1 }
      if (dur <= 30) return { minorInterval: 1, majorInterval: 5 }
      if (dur <= 120) return { minorInterval: 5, majorInterval: 15 }
      if (dur <= 600) return { minorInterval: 15, majorInterval: 60 }
      return { minorInterval: 60, majorInterval: 300 }
    },
    
    // ============ VISIBLE RANGE MANAGEMENT ============
    
    initializeVisibleRange() {
      const padding = this.selectionDuration * 0.1
      this.setVisibleRange(
        this.startTime - padding,
        this.endTime + padding
      )
      this.initialized = true
    },
    
    adjustVisibleRange() {
      if (!this.initialized) return
      
      const selectedRatio = this.selectionDuration / this.visibleDuration
      
      // Zoom in if selection is less than 50% of visible range
      if (selectedRatio < 0.5) {
        const targetDuration = this.selectionDuration / 0.8
        const center = (this.startTime + this.endTime) / 2
        
        this.setVisibleRange(
          center - targetDuration / 2,
          center + targetDuration / 2
        )
      }
    },
    
    setVisibleRange(start, end) {
      let newStart = start
      let newEnd = end
      const duration = end - start
      
      // Clamp to duration bounds
      if (newStart < 0) {
        newStart = 0
        newEnd = Math.min(this.duration, duration)
      } else if (newEnd > this.duration) {
        newEnd = this.duration
        newStart = Math.max(0, this.duration - duration)
      }
      
      this.visibleStart = newStart
      this.visibleEnd = newEnd
    },
    
    // ============ TRACK CLICK HANDLING ============
    
    handleTrackClick(e) {
      if (this.dragging) return
      
      const time = this.clientXToTime(e.clientX)
      const distToStart = Math.abs(time - this.startTime)
      const distToEnd = Math.abs(time - this.endTime)
      
      if (distToStart < distToEnd) {
        this.updateStartTime(time)
      } else {
        this.updateEndTime(time)
      }
    },
    
    updateStartTime(time) {
      const clampedTime = Math.max(0, Math.min(time, this.endTime - 1))
      this.$emit('update:startTime', clampedTime)
    },
    
    updateEndTime(time) {
      const clampedTime = Math.min(this.duration, Math.max(time, this.startTime + 1))
      this.$emit('update:endTime', clampedTime)
    },
    
    // ============ DRAG HANDLING ============
    
    startRangeDrag(e) {
      e.preventDefault()
      e.stopPropagation()
      
      this.dragging = 'range'
      this.dragStartX = this.getClientX(e)
      this.dragStartValue = this.startTime
      this.dragStartEndValue = this.endTime
      this.dragStartVisibleStart = this.visibleStart
      this.dragStartVisibleEnd = this.visibleEnd
      
      this.addDragListeners()
    },
    
    startDrag(handle, e) {
      e.preventDefault()
      e.stopPropagation()
      
      this.dragging = handle
      this.dragStartX = this.getClientX(e)
      this.dragStartValue = handle === 'start' ? this.startTime : this.endTime
      
      this.addDragListeners()
    },
    
    getClientX(e) {
      return e.clientX || (e.touches && e.touches[0] && e.touches[0].clientX) || 0
    },
    
    addDragListeners() {
      document.addEventListener('mousemove', this.onDrag, { passive: false, capture: true })
      document.addEventListener('mouseup', this.stopDrag, { capture: true })
      document.addEventListener('touchmove', this.onDrag, { passive: false, capture: true })
      document.addEventListener('touchend', this.stopDrag, { capture: true })
    },
    
    removeDragListeners() {
      document.removeEventListener('mousemove', this.onDrag, { passive: false, capture: true })
      document.removeEventListener('mouseup', this.stopDrag, { capture: true })
      document.removeEventListener('touchmove', this.onDrag, { passive: false, capture: true })
      document.removeEventListener('touchend', this.stopDrag, { capture: true })
    },
    
    onDrag(e) {
      if (!this.dragging) return
      
      e.preventDefault()
      e.stopPropagation()
      
      const clientX = this.getClientX(e)
      
      if (this.dragging === 'range') {
        this.handleRangeDrag(clientX)
      } else {
        this.handleHandleDrag(clientX)
      }
    },
    
    handleRangeDrag(clientX) {
      const deltaTime = this.calculateDragDelta(clientX)
      const rangeDuration = this.dragStartEndValue - this.dragStartValue
      
      let newStart = this.dragStartValue + deltaTime
      let newEnd = this.dragStartEndValue + deltaTime
      
      // Clamp range to duration bounds
      if (newStart < 0) {
        newStart = 0
        newEnd = rangeDuration
      } else if (newEnd > this.duration) {
        newEnd = this.duration
        newStart = this.duration - rangeDuration
      }
      
      this.$emit('update:startTime', newStart)
      this.$emit('update:endTime', newEnd)
      
      // Move visible range with selection
      this.updateVisibleRangeForDrag(newStart)
      
      // Handle edge scrolling
      const percent = this.clientXToPercent(clientX)
      this.handleEdgeScrolling(percent)
    },
    
    handleHandleDrag(clientX) {
      const time = this.clientXToTime(clientX)
      
      // Update handle position
      if (this.dragging === 'start') {
        this.updateStartTime(time)
      } else if (this.dragging === 'end') {
        this.updateEndTime(time)
      }
      
      // Handle edge scrolling
      const percent = this.clientXToPercent(clientX)
      this.handleEdgeScrolling(percent)
    },
    
    calculateDragDelta(clientX) {
      const track = this.$refs.timelineTrack
      if (!track) return 0
      
      const rect = track.getBoundingClientRect()
      const deltaX = clientX - this.dragStartX
      const deltaPercent = (deltaX / rect.width) * 100
      return (deltaPercent / 100) * this.visibleDuration
    },
    
    updateVisibleRangeForDrag(newStart) {
      const selectionDelta = newStart - this.dragStartValue
      const duration = this.dragStartVisibleEnd - this.dragStartVisibleStart
      
      this.setVisibleRange(
        this.dragStartVisibleStart + selectionDelta,
        this.dragStartVisibleEnd + selectionDelta
      )
    },
    
    handleEdgeScrolling(percent) {
      if (percent < 0) {
        this.stopEdgeScroll()
        return
      }
      
      const edgeThreshold = 10
      const canExpandLeft = this.visibleStart > 0
      const canExpandRight = this.visibleEnd < this.duration
      
      if (percent < edgeThreshold && canExpandLeft) {
        this.startEdgeScroll('left')
      } else if (percent > 100 - edgeThreshold && canExpandRight) {
        this.startEdgeScroll('right')
      } else {
        this.stopEdgeScroll()
      }
    },
    
    // ============ EDGE SCROLLING ============
    
    startEdgeScroll(direction) {
      if (this.edgeScrollInterval) return
      
      this.edgeScrollInterval = setInterval(() => {
        this.performEdgeScroll(direction)
      }, 50)
    },
    
    performEdgeScroll(direction) {
      const expandAmount = this.visibleDuration * 0.05
      
      if (direction === 'left') {
        this.expandLeft(expandAmount)
      } else if (direction === 'right') {
        this.expandRight(expandAmount)
      }
    },
    
    expandLeft(amount) {
      if (this.visibleStart === 0) {
        this.stopEdgeScroll()
        return
      }
      
      this.visibleStart = Math.max(0, this.visibleStart - amount)
      
      // Move handle or range with expansion
      if (this.dragging === 'start') {
        this.updateStartTime(this.startTime - amount)
      } else if (this.dragging === 'range') {
        const newStart = Math.max(0, this.startTime - amount)
        this.$emit('update:startTime', newStart)
        this.$emit('update:endTime', newStart + this.selectionDuration)
      }
    },
    
    expandRight(amount) {
      if (this.visibleEnd === this.duration) {
        this.stopEdgeScroll()
        return
      }
      
      this.visibleEnd = Math.min(this.duration, this.visibleEnd + amount)
      
      // Move handle or range with expansion
      if (this.dragging === 'end') {
        this.updateEndTime(this.endTime + amount)
      } else if (this.dragging === 'range') {
        const newEnd = Math.min(this.duration, this.endTime + amount)
        this.$emit('update:endTime', newEnd)
        this.$emit('update:startTime', newEnd - this.selectionDuration)
      }
    },
    
    stopEdgeScroll() {
      if (this.edgeScrollInterval) {
        clearInterval(this.edgeScrollInterval)
        this.edgeScrollInterval = null
      }
    },
    
    stopDrag(e) {
      this.dragging = null
      this.stopEdgeScroll()
      this.adjustVisibleRange()
      this.removeDragListeners()
    },
    
    // ============ AUDIO PREVIEW ============
    
    getTrackForTime(time) {
      for (const track of this.audioTracks) {
        const trackEnd = track.startOffset + track.duration
        if (time >= track.startOffset && time < trackEnd) {
          return {
            ...track,
            trackTime: time - track.startOffset
          }
        }
      }
      return null
    },
    
    togglePreviewPlayback() {
      if (this.previewIsPlaying) {
        this.stopPreview()
      } else {
        this.playPreview()
      }
    },
    
    playPreview() {
      const audio = this.$refs.previewAudio
      if (!audio || !this.audioTracks.length) return
      
      const track = this.getTrackForTime(this.startTime)
      if (!track) return
      
      this.setupAudioSource(audio, track)
      this.startPlayback(audio, track)
    },
    
    setupAudioSource(audio, track) {
      const trackUrl = track.relativeContentUrl || track.sessionTrackUrl || track.contentUrl
      
      if (audio.src !== trackUrl) {
        audio.src = trackUrl
      }
      
      audio.currentTime = track.trackTime
      this.previewCurrentTrack = track
    },
    
    startPlayback(audio, track) {
      audio.play().catch(err => {
        console.error('Failed to play preview audio:', err)
      })
      
      this.previewIsPlaying = true
      this.trackPlaybackProgress(audio, track)
      this.setupPlaybackEndHandlers(audio)
    },
    
    trackPlaybackProgress(audio, track) {
      const checkTime = () => {
        if (!this.previewIsPlaying) return
        
        this.previewCurrentTime = audio.currentTime
        const currentGlobalTime = track.startOffset + audio.currentTime
        
        if (currentGlobalTime >= this.endTime) {
          this.stopPreview()
        } else {
          requestAnimationFrame(checkTime)
        }
      }
      
      requestAnimationFrame(checkTime)
    },
    
    setupPlaybackEndHandlers(audio) {
      const handleEnd = () => {
        this.stopPreview()
        audio.removeEventListener('ended', handleEnd)
        audio.removeEventListener('pause', handleEnd)
      }
      
      audio.addEventListener('ended', handleEnd)
      audio.addEventListener('pause', handleEnd)
    },
    
    stopPreview() {
      const audio = this.$refs.previewAudio
      if (audio && this.previewIsPlaying) {
        audio.pause()
      }
      this.previewIsPlaying = false
      this.previewCurrentTrack = null
    },
    
    cleanupAudio() {
      const audio = this.$refs.previewAudio
      if (audio) {
        audio.pause()
        audio.src = ''
      }
    }
  },
  beforeDestroy() {
    this.stopDrag()
    this.stopEdgeScroll()
    this.cleanupAudio()
  }
}
</script>
