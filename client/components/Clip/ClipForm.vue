<template>
  <div class="clip-form w-full p-4">
    <form @submit.prevent="handleSubmit">
      <!-- Title Input -->
      <div class="mb-4">
        <label class="block text-xs text-gray-400 mb-1.5" for="clip-title">{{ $strings.LabelClipTitle || 'Title' }}</label>
        <input 
          id="clip-title" 
          v-model="title" 
          type="text" 
          class="w-full h-10 px-3 py-2 rounded bg-primary text-gray-100 border border-gray-600 focus:border-gray-500 focus:outline-none" 
          :placeholder="$strings.LabelClipTitle || 'Enter a title'" 
          required 
        />
      </div>

      <!-- Note Input -->
      <div class="mb-4">
        <label class="block text-xs text-gray-400 mb-1.5" for="clip-note">{{ $strings.LabelClipNote || 'Note' }} ({{ $strings.LabelOptional || 'optional' }})</label>
        <textarea 
          id="clip-note" 
          v-model="note" 
          rows="3" 
          class="w-full px-3 py-2 rounded bg-primary text-gray-100 border border-gray-600 focus:border-gray-500 focus:outline-none text-sm resize-none" 
          :placeholder="$strings.LabelClipNote || 'Enter a note...'"
        ></textarea>
      </div>

      <!-- Duration Display -->
      <div class="mb-4">
        <p class="text-xs text-gray-400 mb-1">{{ $strings.LabelClipDuration || 'Clip Duration' }}</p>
        <p class="text-base font-semibold text-white">{{ $strings.LabelLength || 'Length' }}: {{ clipDuration }}</p>
      </div>

      <!-- Timeline Editor -->
      <Timeline
        :duration="duration"
        :playhead="playhead"
        :audioTracks="audioTracks"
        :startTime="startTime"
        :endTime="endTime"
        @update:startTime="val => startTime = val"
        @update:endTime="val => endTime = val"
      />

      <!-- Timestamp Inputs -->
      <div class="grid grid-cols-2 gap-4 mt-4">
        <div>
          <label class="block text-xs text-gray-400 mb-1.5">Start Time</label>
          <input 
            v-model="startTimeInput"
            @blur="updateStartTimeFromInput"
            @keyup.enter="updateStartTimeFromInput"
            type="text" 
            class="w-full h-9 px-3 py-2 rounded bg-primary text-gray-100 border border-gray-600 focus:border-gray-500 focus:outline-none text-sm font-mono"
            placeholder="0:00"
          />
        </div>
        <div>
          <label class="block text-xs text-gray-400 mb-1.5">End Time</label>
          <input 
            v-model="endTimeInput"
            @blur="updateEndTimeFromInput"
            @keyup.enter="updateEndTimeFromInput"
            type="text" 
            class="w-full h-9 px-3 py-2 rounded bg-primary text-gray-100 border border-gray-600 focus:border-gray-500 focus:outline-none text-sm font-mono"
            placeholder="0:05"
          />
        </div>
      </div>

      <!-- Action Buttons -->
      <div class="flex justify-end gap-2 mt-6">
        <ui-btn color="primary" type="button" @click="$emit('cancel')">{{ $strings.ButtonCancel || 'Cancel' }}</ui-btn>
        <ui-btn color="success" type="submit">{{ $strings.ButtonSave || 'Save' }}</ui-btn>
      </div>
    </form>
  </div>
</template>

<script>
import Timeline from './Timeline.vue'

export default {
  name: 'ClipForm',
  components: { Timeline },
  props: {
    duration: { type: Number, required: true },
    playhead: { type: Number, required: true },
    audioTracks: {
      type: Array,
      default: () => []
    },
    initialStartTime: { type: Number, default: 0 },
    initialEndTime: { type: Number, default: 5 },
    initialTitle: { type: String, default: '' },
    initialNote: { type: String, default: '' }
  },
  data() {
    return {
      startTime: this.initialStartTime,
      endTime: this.initialEndTime,
      title: this.initialTitle,
      note: this.initialNote,
      startTimeInput: '',
      endTimeInput: ''
    }
  },
  watch: {
    startTime(val) {
      this.startTimeInput = this.formatTimeForInput(val)
    },
    endTime(val) {
      this.endTimeInput = this.formatTimeForInput(val)
    },
    initialStartTime(val) {
      this.startTime = val
    },
    initialEndTime(val) {
      this.endTime = val
    },
    initialTitle(val) {
      this.title = val
    },
    initialNote(val) {
      this.note = val
    }
  },
  mounted() {
    this.startTimeInput = this.formatTimeForInput(this.startTime)
    this.endTimeInput = this.formatTimeForInput(this.endTime)
  },
  computed: {
    clipDuration() {
      const durationSeconds = Math.floor(this.endTime - this.startTime)
      const hours = Math.floor(durationSeconds / 3600)
      const minutes = Math.floor((durationSeconds % 3600) / 60)
      const seconds = durationSeconds % 60

      if (hours > 0) {
        return `${hours}h ${minutes}m ${seconds}s`
      } else if (minutes > 0) {
        return `${minutes} minute${minutes !== 1 ? 's' : ''} ${seconds} second${seconds !== 1 ? 's' : ''}`
      } else {
        return `${seconds} second${seconds !== 1 ? 's' : ''}`
      }
    }
  },
  methods: {
    formatTimeForInput(seconds) {
      const totalSeconds = Math.floor(seconds)
      const hours = Math.floor(totalSeconds / 3600)
      const minutes = Math.floor((totalSeconds % 3600) / 60)
      const secs = totalSeconds % 60
      
      if (hours > 0) {
        return `${hours}:${String(minutes).padStart(2, '0')}:${String(secs).padStart(2, '0')}`
      }
      return `${minutes}:${String(secs).padStart(2, '0')}`
    },
    parseTimeInput(timeStr) {
      if (!timeStr) return null
      
      const parts = timeStr.split(':').map(p => parseInt(p.trim()) || 0)
      
      if (parts.length === 3) {
        // h:m:s
        return parts[0] * 3600 + parts[1] * 60 + parts[2]
      } else if (parts.length === 2) {
        // m:s
        return parts[0] * 60 + parts[1]
      } else if (parts.length === 1) {
        // just seconds
        return parts[0]
      }
      
      return null
    },
    updateStartTimeFromInput() {
      const time = this.parseTimeInput(this.startTimeInput)
      if (time !== null) {
        const bounded = Math.max(0, Math.min(time, this.endTime - 1))
        this.startTime = bounded
      }
      // Reset to actual value if invalid
      this.startTimeInput = this.formatTimeForInput(this.startTime)
    },
    updateEndTimeFromInput() {
      const time = this.parseTimeInput(this.endTimeInput)
      if (time !== null) {
        const bounded = Math.min(this.duration, Math.max(time, this.startTime + 1))
        this.endTime = bounded
      }
      // Reset to actual value if invalid
      this.endTimeInput = this.formatTimeForInput(this.endTime)
    },
    handleSubmit() {
      if (this.startTime < 0 || this.endTime <= this.startTime) {
        this.$toast.error('End time must be greater than start time')
        return
      }
      if (!this.title) {
        this.title = this.$formatDatetime(Date.now(), 'YYYY-MM-DD', 'HH:mm:ss')
      }
      this.$emit('save', {
        startTime: this.startTime,
        endTime: this.endTime,
        title: this.title,
        note: this.note
      })
    }
  }
}
</script>
