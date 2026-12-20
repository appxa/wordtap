<script setup lang="ts">
import { computed, onBeforeUnmount, onMounted, ref } from "vue";
import {
  loadPepEnglishManifest,
  type PepEnglishGroup,
  type PepEnglishLessonSummary,
} from "./shared/data/pepEnglishLessons";
import type { CourseLessonSelection } from "./shared/types/app";
import { useCourseMenuProgress } from "./shared/composables/useCourseMenuProgress";
import { loadCourseLessonFromPath } from "./shared/utils/courseLessonSelection";

type PepEnglishStage = "junior" | "senior";

const props = defineProps<{ stage: PepEnglishStage }>();
const emit = defineEmits<{ select: [selection: CourseLessonSelection] }>();

const stageLabel = computed(() => (props.stage === "junior" ? "انگلیسی متوسطه اول" : "انگلیسی متوسطه دوم"));
const open = ref(false);
const searchQuery = ref("");
const { activeGroupId, selectedLessonId, listElement, rememberScroll, setGroup, syncGroups, rememberLesson } = useCourseMenuProgress(`pep-english-${props.stage}`, open, searchQuery);
const groups = ref<PepEnglishGroup[]>([]);
const manifestError = ref("");
const lessonError = ref("");
const loadingLessonId = ref("");

const stageGroups = computed(() => {
  return groups.value.filter((group) => group.stage === props.stage);
});

const activeGroup = computed(() => {
  return stageGroups.value.find((group) => group.id === activeGroupId.value) ?? stageGroups.value[0];
});

const filteredLessons = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase();
  if (!query) {
    return activeGroup.value?.lessons.map((lesson) => ({ group: activeGroup.value!, lesson })) ?? [];
  }
  return stageGroups.value.flatMap((group) => group.lessons
    .filter((lesson) => `${group.title} ${lesson.unitNo} ${lesson.section} ${lesson.title}`.toLocaleLowerCase().includes(query))
    .map((lesson) => ({ group, lesson })));
});

function toggle(): void {
  open.value = !open.value;
  searchQuery.value = "";
  lessonError.value = "";
}

function close(): void {
  open.value = false;
}

async function selectLesson(group: PepEnglishGroup, lesson: PepEnglishLessonSummary): Promise<void> {
  if (loadingLessonId.value) return;
  loadingLessonId.value = lesson.id;
  lessonError.value = "";
  try {
    const selection = await loadCourseLessonFromPath({
      course: "pep-english",
      id: lesson.id,
      path: lesson.jsonPath,
      title: `${group.stageTitle}${group.title} · ${lesson.section} · ${lesson.title}`,
    });
    rememberLesson(group.id, lesson.id);
    emit("select", selection);
    close();
  } catch (error) {
    console.warn("Unable to load PEP English lesson", error);
    lessonError.value = "متن درس موقتاً قابل بارگذاری نیست";
  } finally {
    loadingLessonId.value = "";
  }
}

function handleClickOutside(event: MouseEvent): void {
  const target = event.target;
  if (!(target instanceof Element) || !target.closest(`[data-course-dropdown="pep-english-${props.stage}"]`)) close();
}

onMounted(() => {
  document.addEventListener("mousedown", handleClickOutside);
  void loadPepEnglishManifest()
    .then((manifest) => {
      groups.value = manifest.groups;
      syncGroups(manifest.groups.filter((group) => group.stage === props.stage).map((group) => group.id));
      manifestError.value = "";
    })
    .catch((error: unknown) => {
      console.warn("Unable to load PEP English manifest", error);
      manifestError.value = "فهرست انگلیسی پپ موقتاً قابل بارگذاری نیست";
    });
});

onBeforeUnmount(() => document.removeEventListener("mousedown", handleClickOutside));
</script>

<template>
  <div
    class="nce-dropdown"
    :data-course-dropdown="`pep-english-${stage}`"
  >
    <button
      type="button"
      class="study-button"
      :class="{ 'nce-button-active': open }"
      :aria-expanded="open"
      @click="toggle"
    >
      {{ stageLabel }}
      <span class="nce-caret" :class="{ 'nce-caret-open': open }">▼</span>
    </button>

    <div v-if="open" class="nce-panel" @click.stop>
      <select
        v-if="stageGroups.length"
        :value="activeGroupId"
        class="nce-search"
        aria-label="انتخاب جلد کتاب درسی"
        @change="setGroup(($event.target as HTMLSelectElement).value); lessonError = ''"
      >
        <option v-for="group in stageGroups" :key="group.id" :value="group.id">
          {{ group.title }} · {{ group.lessonCount }} متن
        </option>
      </select>

      <input
        v-model="searchQuery"
        type="search"
        class="nce-search"
        :placeholder="`جستجوی درس‌های ${stageLabel}…`"
        spellcheck="false"
        @click.stop
        @input="lessonError = ''"
      >

      <p v-if="manifestError" class="nce-empty">{{ manifestError }}</p>
      <div v-else ref="listElement" class="nce-list" @scroll="rememberScroll">
        <p v-if="lessonError" class="nce-empty">{{ lessonError }}</p>
        <button
          v-for="item in filteredLessons"
          :key="item.lesson.id"
          type="button"
          class="nce-item"
          :class="{ 'nce-item-last-selected': selectedLessonId === item.lesson.id }"
          :data-lesson-id="item.lesson.id"
          :aria-current="selectedLessonId === item.lesson.id ? 'true' : undefined"
          :disabled="Boolean(loadingLessonId)"
          @click="selectLesson(item.group, item.lesson)"
        >
          <span class="nce-num">{{ item.lesson.unitNo || item.lesson.sequenceNo }}</span>
          <span class="nce-title">
            {{ item.lesson.title }}<small> · {{ item.group.title }} · {{ item.lesson.section }}</small>
          </span>
        </button>
        <p v-if="filteredLessons.length === 0" class="nce-empty">
          {{ groups.length ? "متن درسی یافت نشد" : "در حال بارگذاری متن درس…" }}
        </p>
      </div>
    </div>
  </div>
</template>
