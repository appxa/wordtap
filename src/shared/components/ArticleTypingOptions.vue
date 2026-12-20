<script setup lang="ts">
defineProps<{
  autoSpeak: boolean;
  autoWord: boolean;
  speechDisabled: boolean;
  wordSpeechDisabled: boolean;
}>();
defineEmits<{ autoSpeak: [value: boolean]; autoWord: [value: boolean] }>();
</script>

<template>
  <div class="study-typing-controls">
    <label class="study-typing-toggle">
      <input type="checkbox" :checked="autoSpeak" :disabled="speechDisabled"
        @change="$emit('autoSpeak', ($event.target as HTMLInputElement).checked)" />
      خوانش خودکار جملهٔ جدید
    </label>
    <label class="study-typing-toggle">
      <input type="checkbox" :checked="autoWord" :disabled="wordSpeechDisabled"
        @change="$emit('autoWord', ($event.target as HTMLInputElement).checked)" />
      پس از تایپ، واژهٔ بعدی خودکار خوانده شود
    </label>
    <span v-if="speechDisabled && wordSpeechDisabled" class="study-typing-hint">خوانش موقتاً در دسترس نیست؛ تمرین تایپ همچنان ممکن است.</span>
  </div>
</template>
