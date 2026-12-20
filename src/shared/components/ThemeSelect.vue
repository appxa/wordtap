<script setup lang="ts">
import { useTheme } from "../composables/useTheme";

const { preference, available } = useTheme();
</script>

<template>
  <label v-if="available" class="wt-theme-control">
    <span>پوسته</span>
    <select :value="preference" data-wt-theme>
      <option value="system">همگام با سیستم</option>
      <option value="light">روشن</option>
      <option value="dark">تیره</option>
    </select>
  </label>
</template>
