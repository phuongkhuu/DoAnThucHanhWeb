<script setup>
import InputError from '@/components/InputError.vue';
import InputLabel from '@/components/InputLabel.vue';
import PrimaryButton from '@/components/PrimaryButton.vue';
import TextInput from '@/components/TextInput.vue';
import { Link, useForm, usePage } from '@inertiajs/vue3';

defineProps({
  mustVerifyEmail: {
    type: Boolean,
  },
  status: {
    type: String,
  },
});

const user = usePage().props.auth.user;

const form = useForm({
  name: user.name,
  email: user.email,
});
</script>

<template>
  <section>
    <header>
      <h2 class="text-lg font-medium text-pink-500">
        Thông tin hồ sơ
      </h2>

      <p class="mt-1 text-sm text-pink-400">
        Cập nhật thông tin hồ sơ và địa chỉ email của tài khoản.
      </p>
    </header>

    <form @submit.prevent="form.patch(route('profile.update'))" class="mt-6 space-y-6">
      <div>
        <!-- pass class to InputLabel -->
        <InputLabel for="name" value="Họ và tên" class="text-pink-500" />

        <TextInput
          id="name"
          type="text"
          class="mt-1 block w-full"
          v-model="form.name"
          required
          autofocus
          autocomplete="name"
        />

        <InputError class="mt-2" :message="form.errors.name" />
      </div>

      <div>
        <!-- pass class to InputLabel -->
        <InputLabel for="email" value="Email" class="text-pink-500" />

        <TextInput
          id="email"
          type="email"
          class="mt-1 block w-full"
          v-model="form.email"
          required
          autocomplete="username"
        />

        <InputError class="mt-2" :message="form.errors.email" />
      </div>

      <div v-if="mustVerifyEmail && user.email_verified_at === null">
        <p class="mt-2 text-sm text-pink-500">
          Địa chỉ email của bạn chưa được xác thực.
          <Link
            :href="route('verification.send')"
            method="post"
            as="button"
            class="rounded-md text-sm text-pink-400 underline hover:text-pink-600 focus:outline-none focus:ring-2 focus:ring-pink-500 focus:ring-offset-2"
          >
            Nhấn vào đây để gửi lại email xác thực.
          </Link>
        </p>

        <div v-show="status === 'verification-link-sent'" class="mt-2 text-sm font-medium text-pink-500">
          Một liên kết xác thực mới đã được gửi tới email của bạn.
        </div>
      </div>

      <div class="flex items-center gap-4">
        <PrimaryButton :disabled="form.processing" class="bg-pink-500 border-pink-500 hover:bg-pink-600">
          Lưu
        </PrimaryButton>

        <Transition
          enter-active-class="transition ease-in-out"
          enter-from-class="opacity-0"
          leave-active-class="transition ease-in-out"
          leave-to-class="opacity-0"
        >
          <p v-if="form.recentlySuccessful" class="text-sm text-pink-400">
            Đã lưu.
          </p>
        </Transition>
      </div>
    </form>
  </section>
</template>

<style>
:root{
  --pink-100: #fff0f5;
  --pink-200: #ffe6f2;
  --pink-300: #ff99cc;
  --pink-400: #f48fb1;
  --pink-500: #e75480;
}

/* global fallback: target the label element inside InputLabel component
   (useful if the component renders a <label> with its own classes) */
.InputLabel-fallback label,
label {
  color: var(--pink-500);
}

/* focus ring for inputs */
input:focus {
  box-shadow: 0 0 0 2px rgba(231,84,128,0.12);
}
</style>
