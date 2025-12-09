<script setup>
import InputError from '@/components/InputError.vue';
import InputLabel from '@/components/InputLabel.vue';
import PrimaryButton from '@/components/PrimaryButton.vue';
import TextInput from '@/components/TextInput.vue';
import { useForm } from '@inertiajs/vue3';
import { ref } from 'vue';

const passwordInput = ref(null);
const currentPasswordInput = ref(null);

const form = useForm({
  current_password: '',
  password: '',
  password_confirmation: '',
});

const updatePassword = () => {
  form.put(route('password.update'), {
    preserveScroll: true,
    onSuccess: () => form.reset(),
    onError: () => {
      if (form.errors.password) {
        form.reset('password', 'password_confirmation');
        passwordInput.value.focus();
      }
      if (form.errors.current_password) {
        form.reset('current_password');
        currentPasswordInput.value.focus();
      }
    },
  });
};
</script>

<template>
  <section>
    <header>
      <h2 class="text-lg font-medium text-pink-500">
        Cập nhật mật khẩu
      </h2>

      <p class="mt-1 text-sm text-pink-400">
        Hãy đảm bảo tài khoản của bạn sử dụng mật khẩu dài và ngẫu nhiên để giữ an toàn.
      </p>
    </header>

    <form @submit.prevent="updatePassword" class="mt-6 space-y-6">
      <div>
        <InputLabel for="current_password" value="Mật khẩu hiện tại" class="text-pink-500" />

        <TextInput
          id="current_password"
          ref="currentPasswordInput"
          v-model="form.current_password"
          type="password"
          class="mt-1 block w-full"
          autocomplete="current-password"
        />

        <InputError :message="form.errors.current_password" class="mt-2 text-pink-500" />
      </div>

      <div>
        <InputLabel for="password" value="Mật khẩu mới" class="text-pink-500" />

        <TextInput
          id="password"
          ref="passwordInput"
          v-model="form.password"
          type="password"
          class="mt-1 block w-full"
          autocomplete="new-password"
        />

        <InputError :message="form.errors.password" class="mt-2 text-pink-500" />
      </div>

      <div>
        <InputLabel for="password_confirmation" value="Xác nhận mật khẩu" class="text-pink-500" />

        <TextInput
          id="password_confirmation"
          v-model="form.password_confirmation"
          type="password"
          class="mt-1 block w-full"
          autocomplete="new-password"
        />

        <InputError :message="form.errors.password_confirmation" class="mt-2 text-pink-500" />
      </div>

      <div class="flex items-center gap-4">
        <PrimaryButton
          :disabled="form.processing"
          class="bg-pink-500 border-pink-500 hover:bg-pink-600 focus:ring-pink-500"
        >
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

/* Ensure labels rendered by InputLabel become pink when class forwarding isn't available */
label {
  color: var(--pink-500);
}

/* Input focus ring using the pink palette */
input:focus,
textarea:focus,
select:focus {
  box-shadow: 0 0 0 4px rgba(231,84,128,0.08);
  border-color: var(--pink-500);
}

/* PrimaryButton fallback styling if the component doesn't accept class props */
button.bg-pink-500,
button.bg-pink-500:hover {
  background-color: var(--pink-500);
  border-color: var(--pink-500);
  color: #fff;
}

/* InputError text color fallback */
.input-error,
.input-error * {
  color: var(--pink-500);
}
</style>
