<script setup lang="ts">
import type { ReadingDisplayMode } from "../types/app";
withDefaults(defineProps<{
  modelValue: ReadingDisplayMode;
  counts: { loading: number; missing: number; error: number };
  speechNotice?: string;
  showModes?: boolean;
  showToggle?: boolean;
}>(), { showModes: true, showToggle: true });
defineEmits<{ 'update:modelValue': [mode: ReadingDisplayMode]; retry: [] }>();
</script>

<template>
  <div class="study-display-controls">
    <div class="study-display-toolbar">
      <slot name="settings" />
      <label v-if="showModes && showToggle" class="study-phonetic-toggle">
        <input type="checkbox" :checked="modelValue !== 'original'"
          @change="$emit('update:modelValue', ($event.target as HTMLInputElement).checked ? 'annotated' : 'original')" />
        نمایش آوانگاری
      </label>
      <slot name="actions" />
    </div>
    <div role="status" aria-live="polite" aria-atomic="true"><p v-if="speechNotice" class="study-speech-notice">{{ speechNotice }}</p></div>
    <div v-if="showModes && modelValue !== 'original'" class="study-phonetic-notice">
      <p>آوانگاری واژه‌نامه صرفاً برای مرجع خواندن است؛ خوانش واقعی ممکن است متفاوت باشد.</p>
      <p role="status" aria-live="polite">
        <span v-if="counts.loading">در حال بارگذاری آوانگاری {{ counts.loading }} واژه. </span>
        <span v-if="counts.missing">{{ counts.missing }} واژهٔ متفاوت فعلاً آوانگاری ندارند و به شکل اصلی نگه داشته شدند. </span>
        <span v-if="counts.error">بارگذاری آوانگاری {{ counts.error }} واژهٔ متفاوت ناموفق بود. </span>
      </p>
      <button v-if="counts.error" type="button" class="study-button" :disabled="counts.loading > 0" @click="$emit('retry')">تلاش مجدد برای بارگذاری آوانگاری</button>
    </div>
  </div>
</template>
