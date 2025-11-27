<template>
  <div class="flex px-4 py-3 items-start border-b border-white/10 hover:bg-white/5 cursor-pointer" :class="highlight ? 'bg-primary/10' : ''" @click="$emit('click', clip)">
    <div class="flex-none w-24 text-center">
      <p class="text-xs font-mono text-gray-400">{{ startTimeFormatted }}</p>
      <p class="text-xs text-gray-500">to</p>
      <p class="text-xs font-mono text-gray-400">{{ endTimeFormatted }}</p>
      <p class="text-xs text-gray-500 mt-1">({{ durationFormatted }})</p>
    </div>
    <div class="flex-grow px-3">
      <p class="text-sm font-semibold text-white mb-1">{{ clip.title }}</p>
      <p v-if="clip.note" class="text-xs text-gray-300 whitespace-pre-wrap">{{ clip.note }}</p>
      <p class="text-xs text-gray-500 mt-1">{{ createdAtFormatted }}</p>
    </div>
    <div class="flex-none flex items-center gap-2">
      <button @click.stop="$emit('edit', clip)" class="w-8 h-8 flex items-center justify-center hover:bg-white/10 rounded-full">
        <span class="material-symbols text-lg">edit</span>
      </button>
      <button @click.stop="$emit('delete', clip)" class="w-8 h-8 flex items-center justify-center hover:bg-error/20 text-error rounded-full">
        <span class="material-symbols text-lg">delete</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  props: {
    clip: {
      type: Object,
      required: true
    },
    highlight: Boolean,
    playbackRate: {
      type: Number,
      default: 1
    }
  },
  computed: {
    startTimeFormatted() {
      return this.$secondsToTimestamp(this.clip.startTime)
    },
    endTimeFormatted() {
      return this.$secondsToTimestamp(this.clip.endTime)
    },
    durationFormatted() {
      const duration = this.clip.endTime - this.clip.startTime
      return this.$secondsToTimestamp(duration)
    },
    createdAtFormatted() {
      if (!this.clip.createdAt) return ''
      const dateFormat = this.$store.getters['getServerSetting']('dateFormat')
      const timeFormat = this.$store.getters['getServerSetting']('timeFormat')
      return this.$formatDatetime(new Date(this.clip.createdAt).valueOf(), dateFormat, timeFormat)
    }
  }
}
</script>
