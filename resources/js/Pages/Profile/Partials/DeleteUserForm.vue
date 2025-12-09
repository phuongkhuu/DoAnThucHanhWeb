<script setup>
import DangerButton from '@/components/DangerButton.vue';
import InputError from '@/components/InputError.vue';
import InputLabel from '@/components/InputLabel.vue';
import Modal from '@/components/Modal.vue';
import SecondaryButton from '@/components/SecondaryButton.vue';
import TextInput from '@/components/TextInput.vue';
import { useForm } from '@inertiajs/vue3';
import { nextTick, ref } from 'vue';

const confirmingUserDeletion = ref(false);
const passwordInput = ref(null);

const form = useForm({
  password: '',
});

const confirmUserDeletion = () => {
  confirmingUserDeletion.value = true;

  nextTick(() => passwordInput.value.focus());
};

const deleteUser = () => {
  form.delete(route('profile.destroy'), {
    preserveScroll: true,
    onSuccess: () => closeModal(),
    onError: () => passwordInput.value.focus(),
    onFinish: () => form.reset(),
  });
};

const closeModal = () => {
  confirmingUserDeletion.value = false;

  form.clearErrors();
  form.reset();
};
</script>

<template>
  <section class="space-y-6">
    <header>
      <h2 class="text-lg font-medium text-pink-500">
        Xóa tài khoản
      </h2>

      <p class="mt-1 text-sm text-pink-400">
        Khi bạn xóa tài khoản, tất cả dữ liệu và tài nguyên liên quan sẽ bị xóa vĩnh viễn. Trước khi xóa, hãy tải xuống mọi dữ liệu hoặc thông tin bạn muốn lưu giữ.
      </p>
    </header>

    <!-- Keep this primary action red -->
    <DangerButton
      @click="confirmUserDeletion"
      class="bg-red-600 border-red-600 hover:bg-red-700 focus:ring-red-500"
    >
      Xóa tài khoản
    </DangerButton>

    <Modal :show="confirmingUserDeletion" @close="closeModal">
      <div class="p-6">
        <h2 class="text-lg font-medium text-pink-500">
          Bạn có chắc muốn xóa tài khoản không?
        </h2>

        <p class="mt-1 text-sm text-pink-400">
          Khi tài khoản bị xóa, mọi dữ liệu và tài nguyên liên quan sẽ bị xóa vĩnh viễn. Vui lòng nhập mật khẩu để xác nhận bạn muốn xóa tài khoản.
        </p>

        <div class="mt-6">
          <InputLabel for="password" value="Mật khẩu" class="sr-only" />

          <TextInput
            id="password"
            ref="passwordInput"
            v-model="form.password"
            type="password"
            class="mt-1 block w-3/4"
            placeholder="Mật khẩu"
            @keyup.enter="deleteUser"
          />

          <InputError :message="form.errors.password" class="mt-2 text-pink-500" />
        </div>

        <div class="mt-6 flex justify-end">
          <SecondaryButton
            @click="closeModal"
            class="text-pink-500 border border-pink-100 hover:bg-pink-50"
          >
            Hủy
          </SecondaryButton>

          <!-- Keep the modal's DangerButton red as well -->
          <DangerButton
            class="ms-3 bg-red-600 border-red-600 hover:bg-red-700"
            :class="{ 'opacity-25': form.processing }"
            :disabled="form.processing"
            @click="deleteUser"
          >
            Xóa tài khoản
          </DangerButton>
        </div>
      </div>
    </Modal>
  </section>
</template>

<style>
:root{
  --pink-100: #fff0f5;
  --pink-200: #ffe6f2;
  --pink-300: #ff99cc;
  --pink-400: #f48fb1;
  --pink-500: #e75480;
  --red-600: #dc2626; /* Tailwind red-600 */
  --red-700: #b91c1c; /* Tailwind red-700 */
}

/* Ensure any label text falls back to pink if component doesn't forward classes */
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

/* InputError fallback color */
.input-error,
.input-error * {
  color: var(--pink-500);
}

/* Generic pink button fallback (used for SecondaryButton etc.) */
button.bg-pink-500,
button.bg-pink-500:hover {
  background-color: var(--pink-500);
  border-color: var(--pink-500);
  color: #fff;
}

/* Danger button fallback — keep red */
button.bg-red-600,
button.bg-red-600:hover {
  background-color: var(--red-600);
  border-color: var(--red-600);
  color: #fff;
}

/* Secondary button fallback */
button.text-pink-500 {
  color: var(--pink-500);
}
</style>
