<template>
  <div class="min-h-screen bg-gray-50 text-gray-900">
    <!-- Navbar -->
    <header class="bg-white border-b border-gray-200 sticky top-0 z-10">
      <div class="max-w-5xl mx-auto px-6 py-4 flex justify-between items-center">
        <router-link to="/" class="text-xl font-bold text-blue-600 tracking-tight">
          UserManager
        </router-link>
        
        <nav class="flex items-center gap-6">
          <router-link to="/" class="text-sm font-medium text-gray-600 hover:text-blue-600 transition-colors">
            Dashboard
          </router-link>
          <router-link to="/add" class="text-sm font-medium text-blue-600 bg-blue-50 px-4 py-2 rounded-full hover:bg-blue-100 transition-colors">
            + Tambah User
          </router-link>
        </nav>
      </div>
    </header>

    <!-- Content -->
    <main class="max-w-5xl mx-auto px-6 py-8">
      <slot />
    </main>
    
    <!-- Footer -->
    <footer class="text-center py-8 text-gray-400 text-sm">
      <p>&copy; 2026 User Manager App</p>
    </footer>
  </div>
</template>