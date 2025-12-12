<template>
  <nav class="bg-coffee-900 text-white shadow-lg sticky top-0 z-50 backdrop-blur-sm bg-opacity-95">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between h-20 items-center">
        <div class="flex-shrink-0 flex items-center">
            <router-link to="/" class="font-serif text-3xl font-light tracking-widest text-gold-500 hover:text-white transition-all duration-300 hover:scale-105 transform">
                RIMA'S CAFE
            </router-link>
        </div>
        
        <div class="hidden md:flex space-x-8 items-center">
          <router-link to="/" class="text-sm uppercase tracking-wider font-light hover:text-gold-500 transition-all duration-300 hover:scale-105 transform">Home</router-link>
          <router-link to="/products" class="text-sm uppercase tracking-wider font-light hover:text-gold-500 transition-all duration-300 hover:scale-105 transform">Menu</router-link>
          <router-link to="/about" class="text-sm uppercase tracking-wider font-light hover:text-gold-500 transition-all duration-300 hover:scale-105 transform">About</router-link>
          <router-link to="/contact" class="px-5 py-2 bg-gold-600 hover:bg-gold-500 text-white rounded-full font-light transition-all duration-300 text-sm uppercase tracking-wider hover:scale-105 transform hover:shadow-lg">Contact</router-link>
          <button @click="handleLogin" class="relative group p-2 rounded-full hover:bg-gold-600 transition-all duration-300 hover:scale-110 transform">
            <svg class="w-6 h-6 text-white group-hover:text-gold-200 transition-colors duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
            </svg>
            <span class="absolute -top-1 -right-1 w-3 h-3 bg-gold-500 rounded-full opacity-0 group-hover:opacity-100 transition-opacity duration-300 animate-pulse"></span>
          </button>
        </div>
        
        <!-- Mobile menu with login icon -->
        <div class="md:hidden flex items-center space-x-4">
          <button @click="handleLogin" class="relative group p-2 rounded-full hover:bg-gold-600 transition-all duration-300 hover:scale-110 transform">
            <svg class="w-6 h-6 text-white group-hover:text-gold-200 transition-colors duration-300" fill="none" stroke="currentColor" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path>
            </svg>
            <span class="absolute -top-1 -right-1 w-3 h-3 bg-gold-500 rounded-full opacity-0 group-hover:opacity-100 transition-opacity duration-300 animate-pulse"></span>
          </button>
        </div>
      </div>
    </div>
  </nav>
</template>

<script setup>
const handleLogin = () => {
  // Add your login logic here
  console.log('Login clicked');
  // You can add router navigation or modal opening logic
  // router.push('/login') or openLoginModal()
}
</script>