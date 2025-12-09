<script setup>
import AuthenticatedLayout from '@/layouts/AuthenticatedLayout.vue';
import DeleteUserForm from './Partials/DeleteUserForm.vue';
import UpdatePasswordForm from './Partials/UpdatePasswordForm.vue';
import UpdateProfileInformationForm from './Partials/UpdateProfileInformationForm.vue';
import { Head } from '@inertiajs/vue3';

defineProps({
  mustVerifyEmail: {
    type: Boolean,
  },
  status: {
    type: String,
  },
});
</script>

<template>
  <Head title="Profile" />

  <AuthenticatedLayout>
    <template #header>
      <h2 class="text-xl font-semibold leading-tight text-pink-500">
        Hồ sơ
      </h2>
    </template>

    <div class="py-12">
      <div class="mx-auto max-w-7xl space-y-6 sm:px-6 lg:px-8">
        <div class="bg-white p-4 shadow sm:rounded-lg sm:p-8 border border-pink-100">
          <UpdateProfileInformationForm
            :must-verify-email="mustVerifyEmail"
            :status="status"
            class="max-w-xl"
          />
        </div>

        <div class="bg-white p-4 shadow sm:rounded-lg sm:p-8 border border-pink-100">
          <UpdatePasswordForm class="max-w-xl" />
        </div>

        <div class="bg-white p-4 shadow sm:rounded-lg sm:p-8 border border-pink-100">
          <DeleteUserForm class="max-w-xl" />
        </div>
      </div>
    </div>
  </AuthenticatedLayout>
</template>

<style>
:root{
  --pink-100: #fff0f5;
  --pink-200: #ffe6f2;
  --pink-300: #ff99cc;
  --pink-400: #f48fb1;
  --pink-500: #e75480;
}

/* Optional: small utility to ensure any inner text that used gray is overridden */
.profile-page,
.profile-page h2,
.profile-page .text-sm,
.profile-page .text-base {
  /* no-op placeholder if you want to scope custom CSS later */
}
</style>
