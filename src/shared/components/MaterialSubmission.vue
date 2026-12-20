<script setup lang="ts">
import { ref, useId } from "vue";
import { appAssetUrl } from "../utils/assetUrls";

defineProps<{ emailImageUrl: string }>();

const dialog = ref<HTMLDialogElement | null>(null);
const trigger = ref<HTMLAnchorElement | null>(null);
const suggestionDialog = ref<HTMLDialogElement | null>(null);
const suggestionTrigger = ref<HTMLAnchorElement | null>(null);
const titleId = useId();
const descriptionId = useId();
const suggestionTitleId = useId();
const wechatImageUrl = appAssetUrl("wechat.png");
let backdropPointerDown = false;

function isOutsideDialog(event: MouseEvent): boolean {
  if (!(event.target instanceof HTMLDialogElement)) return false;
  const bounds = event.target.getBoundingClientRect();
  return event.clientX < bounds.left || event.clientX > bounds.right
    || event.clientY < bounds.top || event.clientY > bounds.bottom;
}

function closeFromBackdrop(event: MouseEvent): void {
  if (backdropPointerDown && isOutsideDialog(event)) (event.target as HTMLDialogElement).close();
  backdropPointerDown = false;
}

function rememberPointerDown(event: PointerEvent): void {
  backdropPointerDown = isOutsideDialog(event);
}
</script>

<template>
  <div class="study-material-submission">
    <a ref="trigger" :href="`#${titleId}-dialog`" class="study-material-trigger"
      aria-haspopup="dialog" @click.prevent="dialog?.showModal()">
      ارسال و ثبت منابع
    </a>
    <a ref="suggestionTrigger" :href="`#${suggestionTitleId}-dialog`" class="study-material-trigger"
      aria-haspopup="dialog" @click.prevent="suggestionDialog?.showModal()">
      پیشنهاد برای امکانات سایت
    </a>
    <dialog :id="`${titleId}-dialog`" ref="dialog" class="study-material-dialog" :aria-labelledby="titleId"
      :aria-describedby="descriptionId" @close="trigger?.focus()"
      @pointerdown="rememberPointerDown"
      @click="closeFromBackdrop">
      <div class="study-material-content">
        <h2 :id="titleId">ارسال و ثبت منابع</h2>
        <p :id="descriptionId">از شما دعوت می‌کنیم منابع یادگیری موردنظر برای ثبت را به اشتراک بگذارید؛ لطفاً به نشانی ایمیل زیر ارسال کنید.</p>
        <div class="study-material-email">
          <img :src="emailImageUrl" alt="ایمیل ارسال منابع" width="156" height="21">
        </div>
        <p>لطفاً در ایمیل نام منبع، منشأ و محتوای موردنظر برای ثبت را ذکر و فایل منبع یا پیوند دانلود را پیوست کنید.</p>
        <p class="study-material-subject">موضوع پیشنهادی ایمیل: ارسال و ثبت منابع — نام منبع</p>
        <div class="study-material-footer">
          <button type="button" class="study-button" autofocus @click="dialog?.close()">بستن</button>
        </div>
      </div>
    </dialog>
    <dialog :id="`${suggestionTitleId}-dialog`" ref="suggestionDialog" class="study-material-dialog"
      :aria-labelledby="suggestionTitleId" @close="suggestionTrigger?.focus()"
      @pointerdown="rememberPointerDown" @click="closeFromBackdrop">
      <div class="study-material-content">
        <h2 :id="suggestionTitleId">پیشنهاد برای امکانات سایت</h2>
        <img class="study-material-qr" :src="wechatImageUrl" alt="کد QR ویکت؛ برای افزودن دوست و ارسال پیشنهاد دربارهٔ امکانات سایت اسکن کنید"
          width="820" height="1219">
        <div class="study-material-footer">
          <button type="button" class="study-button" autofocus @click="suggestionDialog?.close()">بستن</button>
        </div>
      </div>
    </dialog>
  </div>
</template>
