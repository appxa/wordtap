<script setup lang="ts">
import { ref } from "vue";
import type {
  ExamProgressRecord,
  ExamProgressStatus,
  ExamReviewState,
  ExamWordEncounterRecord,
} from "./shared/stores/historyStore";

type ExamCategory = "all" | "e1" | "e2" | "cet4" | "cet6";
type ExamStatusFilter = "all" | "not-started" | "in-progress" | "completed";
type ExamSubView = "papers" | "words";
type ExamWordDisplay = "list" | "cards";
type ExamPaper = {
  course: "cet" | "kaoyan-english";
  id: string;
  path: string;
  title: string;
  category: Exclude<ExamCategory, "all">;
  categoryLabel: string;
  sortValue: number;
};

const props = defineProps<{
  notice: { title: string; message: string };
  loading: boolean;
  storageAvailable: boolean;
  stats: { inProgress: number; completed: number; words: number };
  recent: ExamProgressRecord[];
  papers: ExamPaper[];
  words: ExamWordEncounterRecord[];
  lessonOptions: Array<{ value: string; label: string }>;
  subView: ExamSubView;
  search: string;
  category: ExamCategory;
  statusFilter: ExamStatusFilter;
  wordSearch: string;
  wordStateFilter: "all" | ExamReviewState;
  wordLessonFilter: string;
  wordDisplay: ExamWordDisplay;
  revealedWordKey: string;
  importing: boolean;
  feedback: string;
  paperStatus: (paper: ExamPaper) => "not-started" | ExamProgressStatus;
}>();

const emit = defineEmits<{
  (event: "update:subView", value: ExamSubView): void;
  (event: "update:search", value: string): void;
  (event: "update:category", value: ExamCategory): void;
  (event: "update:statusFilter", value: ExamStatusFilter): void;
  (event: "update:wordSearch", value: string): void;
  (event: "update:wordStateFilter", value: "all" | ExamReviewState): void;
  (event: "update:wordLessonFilter", value: string): void;
  (event: "update:wordDisplay", value: ExamWordDisplay): void;
  (event: "openPaper", paper: ExamPaper | ExamProgressRecord): void;
  (event: "completePaper", paper: ExamPaper): void;
  (event: "resetPaper", paper: ExamPaper): void;
  (event: "openWord", record: ExamWordEncounterRecord): void;
  (event: "setWordState", record: ExamWordEncounterRecord, state: ExamReviewState): void;
  (event: "toggleWord", record: ExamWordEncounterRecord): void;
  (event: "exportData"): void;
  (event: "importData", value: Event): void;
}>();

const importInput = ref<HTMLInputElement | null>(null);

function statusLabel(status: "not-started" | ExamProgressStatus): string {
  return status === "completed" ? "تکمیل‌شده" : status === "in-progress" ? "در حال یادگیری" : "شروع نشده";
}

function categoryChanged(event: Event): void {
  emit("update:category", (event.target as HTMLSelectElement).value as ExamCategory);
}
</script>

<template>
  <section class="exam-panel" aria-labelledby="exam-panel-title">
    <header class="exam-panel-head">
      <div>
        <p class="exam-eyebrow">محتوای آزمون + مرور واژه‌های جدید + ثبت پیشرفت</p>
        <h2 id="exam-panel-title">آموزش آزمون</h2>
        <p>یادگیری متمرکز برگه‌های آزمون کنکور ارشد و CET؛ همهٔ سوابق فقط در مرورگر فعلی ذخیره می‌شود.</p>
      </div>
      <div class="exam-backup-actions">
        <button type="button" @click="emit('exportData')">خروجی داده‌های یادگیری</button>
        <button type="button" :disabled="importing" @click="importInput?.click()">
          {{ importing ? "در حال وارد کردن" : "وارد کردن داده‌های یادگیری" }}
        </button>
        <input
          ref="importInput"
          class="sr-only"
          type="file"
          accept="application/json,.json"
          @change="emit('importData', $event)"
        >
      </div>
    </header>

    <p v-if="feedback" class="exam-data-feedback" role="status">{{ feedback }}</p>

    <div class="exam-notice-banner" role="note">
      <strong>{{ notice.title }}</strong>
      <span>{{ notice.message }}</span>
    </div>
    <p v-if="!storageAvailable" class="exam-storage-alert" role="alert">
      پیشرفت محلی موقتاً در دسترس نیست. همچنان می‌توانید برگه‌های آزمون را باز کنید و با کلیک واژه‌ها را جست‌وجو کنید، اما پیشرفت این نوبت ذخیره نخواهد شد.
    </p>

    <div class="exam-stats" aria-label="آمار یادگیری آزمون">
      <article><strong>{{ stats.inProgress }}</strong><span>در حال یادگیری</span></article>
      <article><strong>{{ stats.completed }}</strong><span>تکمیل‌شده</span></article>
      <article><strong>{{ stats.words }}</strong><span>واژه‌های آزمون</span></article>
    </div>

    <nav class="exam-subnav" aria-label="پنل آزمون">
      <button type="button" :class="{ active: subView === 'papers' }" @click="emit('update:subView', 'papers')">برگه‌ها و پیشرفت</button>
      <button type="button" :class="{ active: subView === 'words' }" @click="emit('update:subView', 'words')">واژه‌های آزمون</button>
    </nav>

    <div v-if="loading" class="exam-empty">در حال بارگذاری فهرست آزمون‌ها…</div>

    <template v-else-if="subView === 'papers'">
      <section v-if="recent.length" class="exam-recent" aria-labelledby="exam-recent-title">
        <h3 id="exam-recent-title">ادامهٔ یادگیری</h3>
        <div class="exam-recent-list">
          <button v-for="record in recent" :key="record.key" type="button" @click="emit('openPaper', record)">
            <span>{{ record.title }}</span><small>{{ statusLabel(record.status) }} · بازشده {{ record.openCount }} بار</small>
          </button>
        </div>
      </section>

      <div class="exam-filters">
        <input :value="search" type="search" placeholder="جستجوی سال یا برگهٔ آزمون" aria-label="جستجوی برگهٔ آزمون" @input="emit('update:search', ($event.target as HTMLInputElement).value)">
        <select :value="category" aria-label="دسته‌بندی آزمون" @change="categoryChanged">
          <option value="all">همهٔ آزمون‌ها</option><option value="e1">کنکور ارشد (۱)</option><option value="e2">کنکور ارشد (۲)</option><option value="cet4">CET-4</option><option value="cet6">CET-6</option>
        </select>
        <select :value="statusFilter" aria-label="وضعیت یادگیری" @change="emit('update:statusFilter', ($event.target as HTMLSelectElement).value as ExamStatusFilter)">
          <option value="all">همهٔ وضعیت‌ها</option><option value="not-started">شروع نشده</option><option value="in-progress">در حال یادگیری</option><option value="completed">تکمیل‌شده</option>
        </select>
      </div>

      <div v-if="!papers.length" class="exam-empty">برگهٔ آزمونی مطابق شرایط یافت نشد.</div>
      <div v-else class="exam-paper-list">
        <article v-for="paper in papers" :key="`${paper.course}:${paper.id}`" class="exam-paper-row">
          <div>
            <span class="exam-category">{{ paper.categoryLabel }}</span>
            <h3>{{ paper.title }}</h3>
          </div>
          <span class="exam-status" :data-status="paperStatus(paper)">{{ statusLabel(paperStatus(paper)) }}</span>
          <div class="exam-row-actions">
            <button type="button" class="primary" @click="emit('openPaper', paper)">{{ paperStatus(paper) === "not-started" ? "شروع یادگیری" : "ادامهٔ یادگیری" }}</button>
            <button v-if="paperStatus(paper) !== 'completed'" type="button" @click="emit('completePaper', paper)">علامت‌گذاری به‌عنوان تکمیل‌شده</button>
            <button v-else type="button" @click="emit('resetPaper', paper)">بازنشانی پیشرفت</button>
          </div>
        </article>
      </div>
    </template>

    <template v-else>
      <div class="exam-filters exam-word-filters">
        <input :value="wordSearch" type="search" placeholder="جستجوی واژه، معنی یا جملهٔ اصلی" aria-label="جستجوی واژه‌های آزمون" @input="emit('update:wordSearch', ($event.target as HTMLInputElement).value)">
        <select :value="category" aria-label="دسته‌بندی آزمون" @change="categoryChanged">
          <option value="all">همهٔ آزمون‌ها</option><option value="e1">کنکور ارشد (۱)</option><option value="e2">کنکور ارشد (۲)</option><option value="cet4">CET-4</option><option value="cet6">CET-6</option>
        </select>
        <select :value="wordStateFilter" aria-label="وضعیت مرور" @change="emit('update:wordStateFilter', ($event.target as HTMLSelectElement).value as 'all' | ExamReviewState)">
          <option value="learning">در انتظار مرور</option><option value="known">آشنا</option><option value="all">همهٔ واژه‌های جدید</option>
        </select>
        <select :value="wordLessonFilter" aria-label="برگهٔ منبع" @change="emit('update:wordLessonFilter', ($event.target as HTMLSelectElement).value)">
          <option value="all">همهٔ برگه‌ها</option><option v-for="option in lessonOptions" :key="option.value" :value="option.value">{{ option.label }}</option>
        </select>
      </div>
      <div class="exam-display-toggle" aria-label="نحوهٔ نمایش واژه‌های جدید">
        <button type="button" :class="{ active: wordDisplay === 'list' }" @click="emit('update:wordDisplay', 'list')">فهرست</button>
        <button type="button" :class="{ active: wordDisplay === 'cards' }" @click="emit('update:wordDisplay', 'cards')">کارت</button>
      </div>
      <div v-if="!words.length" class="exam-empty">هنوز واژهٔ جدیدی مطابق شرایط یافت نشد. پس از باز کردن یک برگهٔ آزمون و کلیک روی واژه‌های جدید، اینجا ظاهر می‌شوند.</div>
      <div v-else :class="wordDisplay === 'cards' ? 'exam-word-cards' : 'exam-word-list'">
        <article v-for="record in words" :key="record.key" class="exam-word-item">
          <button class="exam-word-main" type="button" :aria-expanded="revealedWordKey === record.key" @click="emit('toggleWord', record)">
            <strong>{{ record.word }}</strong><span>{{ record.lessonTitle }}</span><small>برخورد {{ record.count }} بار · {{ record.reviewState === "known" ? "آشنا" : "در انتظار مرور" }}</small>
          </button>
          <div v-if="revealedWordKey === record.key" class="exam-word-detail">
            <p class="exam-word-meaning">{{ record.meaning || "فعلاً معنی‌ای ثبت نشده است" }}</p>
            <p v-if="record.context" lang="en">{{ record.context }}</p>
          </div>
          <div class="exam-row-actions">
            <button type="button" class="primary" @click="emit('setWordState', record, 'known')">آشناست</button>
            <button type="button" @click="emit('setWordState', record, 'learning')">مرور دوباره</button>
            <button type="button" @click="emit('openWord', record)">بازگشت به برگهٔ آزمون</button>
          </div>
        </article>
      </div>
    </template>
  </section>
</template>
