<template>
  <Layout>
    <div class="max-w-xl mx-auto py-8">
      <div class="mb-8">
        <h2 class="text-2xl font-bold text-gray-900">Tambah Pengguna Baru</h2>
        <p class="text-gray-500 text-sm">Lengkapi data di bawah untuk menambahkan user ke dalam sistem.</p>
      </div>
      
      <form @submit.prevent="submitUser" class="bg-white p-6 md:p-8 rounded-2xl shadow-sm border border-gray-100">
        <div class="space-y-5">
          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1.5">Nama Lengkap</label>
            <input v-model="form.name" type="text" placeholder="Contoh: Budi Santoso" 
              class="w-full px-4 py-2.5 rounded-lg border border-gray-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-none transition-all" required />
          </div>

          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1.5">Alamat Email</label>
            <input v-model="form.email" type="email" placeholder="budi@email.com" 
              class="w-full px-4 py-2.5 rounded-lg border border-gray-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-none transition-all" required />
          </div>

          <div>
            <label class="block text-sm font-semibold text-gray-700 mb-1.5">URL Foto Profil</label>
            <input v-model="form.avatar" type="url" placeholder="https://image.url" 
              class="w-full px-4 py-2.5 rounded-lg border border-gray-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-500/10 outline-none transition-all" />
          </div>
        </div>

        <div class="mt-8 flex gap-3">
          <button type="button" @click="router.back()" 
            class="px-5 py-2.5 rounded-lg bg-gray-100 hover:bg-gray-200 text-gray-700 font-medium transition-colors">
            Batal
          </button>
          <button type="submit" :disabled="isSubmitting"
            class="flex-1 px-5 py-2.5 rounded-lg bg-blue-600 hover:bg-blue-700 text-white font-semibold shadow-lg shadow-blue-600/20 transition-all active:scale-[0.98]">
            {{ isSubmitting ? 'Memproses...' : 'Simpan Pengguna' }}
          </button>
        </div>
      </form>
    </div>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import Layout from '../components/Layout.vue'
import { useRouter } from 'vue-router'

const form = ref({ name: '', email: '', avatar: '' })
const isSubmitting = ref(false)
const router = useRouter()

const submitUser = async () => {
  isSubmitting.value = true
//api
  await fetch('https://6a51e66f78ecba6073e246c6.mockapi.io/users', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })
  router.push('/')
  //api
}
</script>