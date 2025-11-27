<template>
  <modals-modal v-model="show" name="clips" :width="700" :height="'unset'">
    <template #outer>
      <div class="absolute top-0 left-0 p-5 w-2/3 overflow-hidden">
        <p class="text-3xl text-white truncate">{{ $strings.LabelYourClips }}</p>
      </div>
    </template>
    <div v-if="show" class="w-full rounded-lg bg-bg box-shadow-md relative" style="max-height: 80vh">
      <!-- Tabbed navigation for Clips/Bookmarks -->
      <div class="flex border-b border-white/10">
        <button class="px-4 py-2 border-b-2" :class="activeTab === 'clips' ? 'border-blue-500 text-blue-500 font-semibold' : 'border-transparent text-gray-400'" @click="activeTab = 'clips'">
          {{ $strings.LabelClips }}
        </button>
        <button class="px-4 py-2 border-b-2" :class="activeTab === 'bookmarks' ? 'border-blue-500 text-blue-500 font-semibold' : 'border-transparent text-gray-400'" @click="activeTab = 'bookmarks'">
          {{ $strings.LabelBookmarks }}
        </button>
      </div>

      <!-- Clips Tab -->
      <div v-if="activeTab === 'clips'" class="flex flex-col" style="max-height: calc(80vh - 60px)">
        <!-- Clips List -->
        <div v-if="clips.length" class="flex-grow overflow-y-auto">
          <modals-clips-clip-item 
            v-for="clip in clips" 
            :key="clip.id" 
            :clip="clip" 
            :highlight="isClipActive(clip)" 
            :playback-rate="playbackRate" 
            @click="clickClip" 
            @edit="editClip" 
            @delete="deleteClip" 
          />
        </div>
        <div v-else class="flex h-32 items-center justify-center">
          <p class="text-lg text-gray-400">{{ $strings.MessageNoClips || 'No clips yet' }}</p>
        </div>

        <!-- Add Clip Button / Clip Form -->
        <div class="border-t border-white/10 p-4">
          <div v-if="!showClipForm && canCreateClip && !hideCreate">
            <ui-btn color="success" small class="w-full" @click="createNewClip">
              <span class="material-symbols text-sm">add</span>
              <span class="ml-2">{{ $strings.LabelCreateClip || 'Create Clip' }}</span>
            </ui-btn>
          </div>
          <div v-else-if="showClipForm">
            <ClipForm
              :duration="audioDuration"
              :playhead="currentTime"
              :audioTracks="audioTracks"
              :initialStartTime="selectedClip ? selectedClip.startTime : newClipStartTime"
              :initialEndTime="selectedClip ? selectedClip.endTime : newClipEndTime"
              :initialTitle="selectedClip ? selectedClip.title : ''"
              :initialNote="selectedClip ? selectedClip.note : ''"
              @save="handleClipFormSave"
              @cancel="cancelClipForm"
            />
          </div>
        </div>
      </div>

      <!-- Bookmarks Tab -->
      <div v-if="activeTab === 'bookmarks'" class="p-4">
        <div class="flex h-32 items-center justify-center">
          <p class="text-lg text-gray-400">{{ $strings.MessageNoBookmarks || 'Bookmarks feature coming soon' }}</p>
        </div>
      </div>
    </div>
  </modals-modal>
</template>

<script>
import ClipForm from '../Clip/ClipForm.vue'

export default {
  name: 'ClipsModal',
  components: {
    ClipForm
  },
  props: {
    value: Boolean,
    currentTime: {
      type: Number,
      default: 0
    },
    libraryItemId: String,
    episodeId: String,
    audioTracks: {
      type: Array,
      default: () => []
    },
    playbackRate: {
      type: Number,
      default: 1
    },
    audioDuration: {
      type: Number,
      default: 3600
    },
    hideCreate: Boolean
  },
  data() {
    return {
      clips: [],
      selectedClip: null,
      showClipForm: false,
      activeTab: 'clips'
    }
  },
  watch: {
    show(newVal) {
      if (newVal) {
        this.loadClips()
        this.showClipForm = true
        this.selectedClip = null
      }
    }
  },
  computed: {
    show: {
      get() {
        return this.value
      },
      set(val) {
        this.$emit('input', val)
      }
    },
    canCreateClip() {
      return !!this.libraryItemId
    },
    newClipStartTime() {
      if (this.selectedClip) return this.selectedClip.startTime
      const currentSeconds = Math.floor(this.currentTime / (this.playbackRate || 1))
      return Math.max(0, currentSeconds - 2)
    },
    newClipEndTime() {
      if (this.selectedClip) return this.selectedClip.endTime
      const currentSeconds = Math.floor(this.currentTime / (this.playbackRate || 1))
      return Math.min(this.audioDuration, currentSeconds + 8)
    }
  },
  methods: {
    async loadClips() {
      if (!this.libraryItemId) return
      
      try {
        this.clips = await this.$store.dispatch('user/fetchItemClips', {
          libraryItemId: this.libraryItemId,
          episodeId: this.episodeId
        })
      } catch (error) {
        console.error('Failed to load clips', error)
        this.$toast.error('Failed to load clips')
      }
    },
    isClipActive(clip) {
      const currentSeconds = this.currentTime / (this.playbackRate || 1)
      return currentSeconds >= clip.startTime && currentSeconds <= clip.endTime
    },
    createNewClip() {
      this.selectedClip = null
      this.showClipForm = true
    },
    editClip(clip) {
      this.selectedClip = clip
      this.showClipForm = true
    },
    deleteClip(clip) {
      const payload = {
        message: this.$strings.MessageConfirmDeleteClip,
        callback: (confirmed) => {
          if (confirmed) {
            this.$store.dispatch('user/deleteClip', clip.id)
              .then(() => {
                this.$toast.success(this.$strings.ToastClipRemoveSuccess || 'Clip deleted')
                this.loadClips()
              })
              .catch((error) => {
                this.$toast.error(this.$strings.ToastRemoveFailed || 'Failed to delete clip')
                console.error(error)
              })
          }
        },
        type: 'yesNo'
      }
      this.$store.commit('globals/setConfirmPrompt', payload)
    },
    clickClip(clip) {
      this.editClip(clip)
    },
    cancelClipForm() {
      this.showClipForm = false
      this.selectedClip = null
    },
    async handleClipFormSave({ startTime, endTime, title, note }) {
      try {
        if (this.selectedClip) {
          await this.$store.dispatch('user/updateClip', {
            clipId: this.selectedClip.id,
            updates: { startTime, endTime, title, note }
          })
          this.$toast.success(this.$strings.ToastClipUpdateSuccess || 'Clip updated')
        } else {
          await this.$store.dispatch('user/createClip', {
            libraryItemId: this.libraryItemId,
            episodeId: this.episodeId,
            startTime,
            endTime,
            title,
            note
          })
          this.$toast.success(this.$strings.ToastClipCreateSuccess || 'Clip created')
        }
        
        await this.loadClips()
        this.showClipForm = false
        this.selectedClip = null
      } catch (error) {
        const message = this.selectedClip 
          ? (this.$strings.ToastClipUpdateFailed || 'Failed to update clip')
          : (this.$strings.ToastClipCreateFailed || 'Failed to create clip')
        this.$toast.error(message)
        console.error(error)
      }
    }
  }
}
</script>

