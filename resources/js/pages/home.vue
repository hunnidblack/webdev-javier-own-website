<template>
  <div>
    <div class="relative h-[600px] flex items-center justify-center text-center text-white overflow-hidden">
        <div class="absolute inset-0 bg-[url('https://images.unsplash.com/photo-1497935586351-b67a49e012bf?ixlib=rb-1.2.1&auto=format&fit=crop&w=1951&q=80')] bg-cover bg-center transform scale-100 hover:scale-105 transition-transform duration-[10000ms]">
            <div class="absolute inset-0 bg-gradient-to-b from-black/70 via-black/60 to-black/70"></div>
        </div>

        <div class="relative z-10 px-4 max-w-4xl animate-fade-in-up">
            <span class="block text-gold-500 text-lg md:text-xl font-light uppercase tracking-[0.2em] mb-4 animate-fade-in" style="animation-delay: 0.2s;">Est. 2025</span>
            <h1 class="text-5xl md:text-7xl font-serif font-light mb-6 leading-tight animate-fade-in-up" style="animation-delay: 0.4s;">
                Welcome to <br> <span class="text-gold-500">Rima's Cafe</span>
            </h1>
            <p class="text-lg md:text-xl text-gray-200 mb-8 max-w-2xl mx-auto font-light animate-fade-in-up" style="animation-delay: 0.6s;">
                Where artisan roasting meets community. Experience the perfect brew in a space designed for you.
            </p>
            <div class="space-x-4 animate-fade-in-up" style="animation-delay: 0.8s;">
                <router-link to="/products" class="bg-gold-600 hover:bg-gold-500 text-white px-8 py-3 rounded-full font-light transition-all duration-300 hover:scale-110 transform hover:shadow-2xl hover:shadow-gold-500/50 inline-block">View Menu</router-link>
                <router-link to="/about" class="border-2 border-white hover:bg-white hover:text-coffee-900 text-white px-8 py-3 rounded-full font-light transition-all duration-300 hover:scale-110 transform inline-block">Our Story</router-link>
            </div>
        </div>
    </div>

    <div class="py-20 max-w-7xl mx-auto px-4">
        <div class="grid md:grid-cols-3 gap-10">
            <div class="text-center p-8 border border-coffee-200 rounded-xl hover:shadow-2xl transition-all duration-500 hover:scale-105 transform hover:border-gold-500 group bg-white">
                <div class="text-5xl mb-4 transform group-hover:scale-125 group-hover:rotate-12 transition-all duration-500">☕</div>
                <h3 class="font-serif text-2xl font-light mb-3 text-coffee-900 group-hover:text-gold-600 transition-colors duration-300">Premium Beans</h3>
                <p class="text-gray-600 font-light">Sourced directly from sustainable farms in Ethiopia and Colombia.</p>
            </div>
            <div class="text-center p-8 border border-coffee-200 rounded-xl hover:shadow-2xl transition-all duration-500 hover:scale-105 transform hover:border-gold-500 group bg-white" style="animation-delay: 0.1s;">
                <div class="text-5xl mb-4 transform group-hover:scale-125 group-hover:rotate-12 transition-all duration-500">🥐</div>
                <h3 class="font-serif text-2xl font-light mb-3 text-coffee-900 group-hover:text-gold-600 transition-colors duration-300">Fresh Pastries</h3>
                <p class="text-gray-600 font-light">Baked fresh in our kitchen every single morning at 5 AM.</p>
            </div>
            <div class="text-center p-8 border border-coffee-200 rounded-xl hover:shadow-2xl transition-all duration-500 hover:scale-105 transform hover:border-gold-500 group bg-white" style="animation-delay: 0.2s;">
                <div class="text-5xl mb-4 transform group-hover:scale-125 group-hover:rotate-12 transition-all duration-500">🌱</div>
                <h3 class="font-serif text-2xl font-light mb-3 text-coffee-900 group-hover:text-gold-600 transition-colors duration-300">Eco Friendly</h3>
                <p class="text-gray-600 font-light">Compostable cups and a commitment to zero waste.</p>
            </div>
        </div>
    </div>
  </div>
</template>

<style scoped>
@keyframes fade-in {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes fade-in-up {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.animate-fade-in {
  animation: fade-in 1s ease-out forwards;
  opacity: 0;
}

.animate-fade-in-up {
  animation: fade-in-up 1s ease-out forwards;
  opacity: 0;
}
</style>