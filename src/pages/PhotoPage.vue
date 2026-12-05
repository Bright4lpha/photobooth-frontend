<template>
  <q-page id="photo-page" class="q-pa-none full-height">
    <PreviewStream
      :index_device="configurationStore.configuration.cameras.index_backend_video"
      :frame-overlay="frameOverlay"
      :fixed-size="fixedSize"
      :enable-blurred-background-stream="configurationStore.configuration.uisettings.livestream_blurredbackground"
      :enable-mirror-effect-stream="configurationStore.configuration.uisettings.livestream_mirror_effect"
      :blurredbackground-high-framerate="configurationStore.configuration.uisettings.livestream_blurredbackground_high_framerate"
    />

    <div v-if="stateStore.isStateCountdown" id="photo-countdown" class="full-height full-width column justify-center content-center">
      <CountdownTimer
        :duration="stateStore.jobmodel.duration"
        :message-duration="configurationStore.configuration.uisettings.TAKEPIC_MSG_TIME"
        :message-text="configurationStore.configuration.uisettings.TAKEPIC_MSG_TEXT"
      />
    </div>

    <MediaItemPreviewViewer
      v-if="stateStore.isStateProcessing && stateStore.jobmodel.typ === 'image' && stateStore.jobmodel.preview_capture_id"
      class="fixed-full"
      :src="`/api/processing/approval/${stateStore.jobmodel.preview_capture_id}`"
      :is-processing="true"
    />
    <div v-else-if="stateStore.isStateProcessing" class="full-height full-width column justify-center content-center photo-processing">
      <q-spinner-grid size="20em" />
    </div>

    <MediaItemApprovalViewer
      v-if="stateStore.isStateApproval && stateStore.jobmodel.approval_id"
      :approval_id="stateStore.jobmodel.approval_id"
      :number_captures_taken="stateStore.jobmodel.number_captures_taken"
      :total_captures_to_take="stateStore.jobmodel.total_captures_to_take"
    />

    <q-btn
      v-if="stateStore.isStateIdle"
      id="photo-page-take-photo"
      class="action-button photo-capture-button"
      color="primary"
      no-caps
      rounded
      stack
      :disable="!hasImageAction"
      @click="takePhoto"
    >
      <q-icon name="sym_o_photo_camera" />
      <div>{{ $t('BTN_LABEL_TAKE_PHOTO') }}</div>
    </q-btn>
  </q-page>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useMainStore } from '@/stores/main-store'
import { useConfigurationStore } from '@/stores/configuration-store'
import { useStateStore } from '@/stores/state-store'
import { remoteProcedureCall } from '@/util/fetch_api.js'
import CountdownTimer from '@/components/CountdownTimer.vue'
import MediaItemApprovalViewer from '@/components/MediaItemApprovalViewer.vue'
import MediaItemPreviewViewer from '@/components/MediaItemPreviewViewer.vue'
import PreviewStream from '@/components/PreviewStream.vue'
import type { UiFrameOverlay } from '@/dto/generated'
import type { TriggerSchema } from '@/types/trigger-schema'
import type { Size2D } from '@/util/streamRenderer.ts'

const mainStore = useMainStore()
const configurationStore = useConfigurationStore()
const stateStore = useStateStore()

const hasImageAction = computed(() => configurationStore.configuration.actions.image.length > 0)

const fixedSize = computed((): Size2D | null => {
  const captureDefinition = stateStore.jobmodel.captures_definition

  if (!captureDefinition) return null

  return {
    width: captureDefinition.width,
    height: captureDefinition.height,
  }
})

const frameOverlay = computed((): UiFrameOverlay | null => {
  const idleFrameOverlay = configurationStore.configuration.uisettings.livestream_frameoverlay

  if ((stateStore.isStateIdle || stateStore.isStateCountdown) && idleFrameOverlay.enable && idleFrameOverlay.image) {
    return idleFrameOverlay as UiFrameOverlay
  }

  return null
})

const takePhoto = () => {
  const action = configurationStore.configuration.actions.image[0]
  if (!action) return

  const trigger: TriggerSchema = {
    action: 'actions/image',
    config_index: 0,
    show_button: action.trigger.ui_trigger.show_button,
    title: action.trigger.ui_trigger.title,
    icon: action.trigger.ui_trigger.icon,
    use_custom_color: action.trigger.ui_trigger.use_custom_color,
    custom_color: action.trigger.ui_trigger.custom_color,
  }
  mainStore.lastAction = trigger
  remoteProcedureCall('/api/actions/image/0')
}
</script>

<style lang="scss">
#photo-page {
  position: relative;
  overflow: hidden;
  background: $grey-2;
}

#photo-countdown {
  position: absolute;
  inset: 0;
  z-index: 4;
}

.photo-processing {
  position: absolute;
  inset: 0;
  z-index: 3;
}

.photo-capture-button {
  position: absolute;
  bottom: 3rem;
  left: 50%;
  z-index: 3;
  min-width: 13rem;
  min-height: 8rem;
  transform: translateX(-50%);
}
</style>
