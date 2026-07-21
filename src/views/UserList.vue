<template>
  <Layout>
    <div class="max-w-5xl mx-auto py-8">
      <!-- Header List -->
      <div class="flex justify-between items-end mb-6">
        <div>
          <h2 class="text-2xl font-bold text-gray-900">Daftar Pengguna</h2>
          <p class="text-gray-500 text-sm">Kelola seluruh data pengguna yang terdaftar.</p>
        </div>
        <router-link to="/add" class="px-5 py-2.5 bg-blue-600 hover:bg-blue-700 text-white font-medium rounded-lg transition-all shadow-lg shadow-blue-600/20">
          + Tambah User
        </router-link>
      </div>

      <!-- Tabel List -->
      <div class="bg-white rounded-2xl shadow-sm border border-gray-100 overflow-hidden">
        <div v-if="loading" class="p-10 text-center text-gray-400">Memuat data...</div>
        
        <table v-else class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-gray-50 border-b border-gray-100 text-gray-600 text-sm uppercase tracking-wider">
              <th class="px-6 py-4 font-semibold">Profil</th>
              <th class="px-6 py-4 font-semibold">Nama</th>
              <th class="px-6 py-4 font-semibold">Email</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-50">
            <tr v-for="user in users" :key="user.id" class="hover:bg-gray-50 transition-colors">
              <td class="px-6 py-4">
                <img :src="user.avatar" alt="avatar" class="w-12 h-12 rounded-full object-cover border border-gray-100" />
              </td>
              <td class="px-6 py-4 font-medium text-gray-800">{{ user.name }}</td>
              <td class="px-6 py-4 text-gray-500">{{ user.email }}</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Layout from '../components/Layout.vue'

const users = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    const res = await fetch('https://6a51e66f78ecba6073e246c6.mockapi.io/users')
    users.value = await res.json()
  } catch (error) {
    console.error("Gagal memuat data", error)
  } finally {
    loading.value = false
  }
})
</script>