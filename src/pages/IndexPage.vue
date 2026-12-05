<template>
  <q-page id="index-page" class="q-pa-none full-height">
    <preview-stream
      v-if="showPreviewThrottled"
      :index_device="configurationStore.configuration.cameras.index_backend_video"
      :frame-overlay="frameOverlay"
      :fixed-size="fixedSize"
      :enable-blurred-background-stream="configurationStore.configuration.uisettings.livestream_blurredbackground"
      :enable-mirror-effect-stream="configurationStore.configuration.uisettings.livestream_mirror_effect"
      :blurredbackground-high-framerate="configurationStore.configuration.uisettings.livestream_blurredbackground_high_framerate"
    ></preview-stream>

    <!-- layer display processing spinner grid to show user computer working hard ON IMAGES with a preview -->
    <MediaItemPreviewViewer
      v-if="stateStore.isStateProcessing && stateStore.jobmodel.typ === 'image' && stateStore.jobmodel.preview_capture_id"
      class="fixed-full"
      :src="`/api/processing/approval/${stateStore.jobmodel.preview_capture_id}`"
      :is-processing="true"
    />

    <!-- layer display processing spinner grid to show user computer working hard ON NON-IMAGES without a preview -->
    <div v-else-if="stateStore.isStateProcessing" class="full-height full-width column justify-center content-center" style="position: absolute">
      <q-spinner-grid size="20em" />
    </div>

    <!-- layer display the countdown timer -->
    <div
      v-if="stateStore.isStateCountdown"
      id="frontpage-countdown"
      class="full-height full-width column justify-center content-center"
      style="position: absolute"
    >
      <countdown-timer
        ref="countdowntimer"
        :duration="stateStore.jobmodel.duration"
        :message-duration="configurationStore.configuration.uisettings.TAKEPIC_MSG_TIME"
        :message-text="configurationStore.configuration.uisettings.TAKEPIC_MSG_TEXT"
      ></countdown-timer>
    </div>

    <!-- dialog for approval -->
    <div v-if="stateStore.isStateApproval && stateStore.jobmodel.approval_id">
      <MediaItemApprovalViewer
        :approval_id="stateStore.jobmodel.approval_id"
        :number_captures_taken="stateStore.jobmodel.number_captures_taken"
        :total_captures_to_take="stateStore.jobmodel.total_captures_to_take"
      >
      </MediaItemApprovalViewer>
    </div>

    <div v-if="stateStore.isStateIdle" class="home-actions">
      <q-btn id="frontpage-button-to-photo" color="primary" no-caps rounded to="/photo" class="action-button home-action-button">
        <q-icon name="sym_o_photo_camera" />
        <div>{{ $t('BTN_LABEL_MAINPAGE_TAKE_PHOTO') }}</div>
      </q-btn>
      <q-btn id="frontpage-button-to-gallery" color="primary" no-caps rounded to="/gallery" class="action-button home-action-button">
        <q-icon name="sym_o_photo_library" />
        <div>{{ $t('BTN_LABEL_MAINPAGE_TO_GALLERY') }}</div>
      </q-btn>
    </div>

    <q-page-sticky position="top-right" class="q-ma-lg">
      <div v-if="stateStore.isStateIdle">
        <div class="q-gutter-md">
          <q-btn
            v-if="configurationStore.configuration.uisettings.show_admin_on_frontpage"
            id="frontpage-button-to-admin"
            rounded
            color="transparent"
            no-caps
            class="action-button action-button-admin glass-effect"
            :class="{ 'action-button-admin-invisible': adminButtonInvisible }"
            @click="onBtnAdminClick"
          >
            <q-icon left name="sym_o_admin_panel_settings" />
            <div class="gt-sm">{{ $t('BTN_LABEL_MAINPAGE_TO_ADMIN') }}</div>
          </q-btn>
        </div>
      </div>
    </q-page-sticky>

    <!-- video state controls -->
    <q-page-sticky v-if="stateStore.isStateRecording" id="frontpage-indicator-recording" position="top-right" :offset="[25, 25]" align="center">
      <q-spinner-puff color="red" size="12em" thickness="20" />
    </q-page-sticky>
    <q-page-sticky v-if="stateStore.isStateRecording" id="frontpage-indicator-stop-recording" position="bottom" :offset="[0, 25]" align="center">
      <q-btn stack rounded no-caps color="negative" class="action-button glass-effect" @click="stopRecordingVideo()">
        <q-icon name="sym_o_stop_circle" />
        <div>{{ $t('Stop recording') }}</div>
      </q-btn>
    </q-page-sticky>
  </q-page>
</template>

<script setup lang="ts">
import { useRouter } from 'vue-router'
import { watchDebounced, refThrottled } from '@vueuse/core'
import { computed, ref } from 'vue'
import { remoteProcedureCall } from '@/util/fetch_api.js'
import { useStateStore } from '@/stores/state-store'
import { useConfigurationStore } from '@/stores/configuration-store'
import CountdownTimer from '@/components/CountdownTimer.vue'
import { default as PreviewStream } from '@/components/PreviewStream.vue'
import MediaItemApprovalViewer from '@/components/MediaItemApprovalViewer.vue'
import MediaItemPreviewViewer from '@/components/MediaItemPreviewViewer.vue'
import type { UiFrameOverlay } from '@/dto/generated'
import type { Size2D } from '@/util/streamRenderer.ts'
const stateStore = useStateStore()
const configurationStore = useConfigurationStore()
const router = useRouter()
const btnAdminClickCounter = ref(0)

watchDebounced(
  btnAdminClickCounter,
  () => {
    if (btnAdminClickCounter.value >= 5) {
      router.push('/admin')
    }
    btnAdminClickCounter.value = 0
  },
  { debounce: 500 }
)
const adminButtonInvisible = computed(() => {
  return configurationStore.configuration.uisettings.admin_button_invisible
})

const showPreview = computed(() => {
  const enabledWhenActive = configurationStore.configuration.uisettings.enable_livestream_when_active
  const machineRecord = stateStore.isStateRecording
  const machineCounting = stateStore.isStateCountdown
  const machineCapture = stateStore.isStateCapture

  return ((machineCounting || machineCapture) && enabledWhenActive) || machineRecord
})
// following is to avoid short time preview requested. there is a race condition when the state machine finishes and short time target is present.
// right after present it changes to finished and so the route is changed to presenter + the preview component is enabled which causes issues because
// just a moment later it's disabled again.
const showPreviewThrottled = refThrottled(showPreview, 500)

const fixedSize = computed((): Size2D | null => {
  console.log('fixedSize determined:')
  console.info(stateStore.jobmodel)
  const captureDefinition = stateStore.jobmodel.captures_definition

  if (captureDefinition) {
    return {
      width: captureDefinition.width,
      height: captureDefinition.height,
    }
  } else {
    return null
  }
})
const frameOverlay = computed((): UiFrameOverlay | null => {
  const idleFrameOverlay = configurationStore.configuration.uisettings.livestream_frameoverlay

  if ((stateStore.isStateIdle || stateStore.isStateCountdown) && idleFrameOverlay.enable && idleFrameOverlay.image) {
    return idleFrameOverlay as UiFrameOverlay
  }

  return null
})

const onBtnAdminClick = () => {
  if (adminButtonInvisible.value) {
    btnAdminClickCounter.value++
  } else {
    router.push('/admin')
  }
}
const stopRecordingVideo = () => {
  remoteProcedureCall('/api/processing/next')
}
</script>

<style lang="scss">
#index-page {
  background: $grey-8;
}

.home-actions {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  padding: 2rem;
}

.home-action-button {
  min-width: 13rem;
  min-height: 12rem;
  gap: 0.75rem;
}

// if button shall be invisible, set it to transparent and on mouseover use default cursor, no pointer
.action-button-admin-invisible {
  opacity: 0;
  cursor: default;
}

@media (max-width: 600px) {
  .home-actions {
    flex-direction: column;
  }

  .home-action-button {
    min-width: 12rem;
    min-height: 8rem;
  }
}
</style>
