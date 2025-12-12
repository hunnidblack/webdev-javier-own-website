<template>
  <div class="py-16 bg-gradient-to-b from-white to-gray-50">
    <div class="max-w-7xl mx-auto px-4">
      <div class="text-center mb-16 animate-fade-in-up">
        <h1 class="text-4xl md:text-5xl font-serif font-light text-coffee-900 mb-4">Our Menu</h1>
        <div class="w-24 h-1 bg-gold-500 mx-auto transform scale-x-0 group-hover:scale-x-100 transition-transform duration-500"></div>
        <p class="mt-4 text-gray-600 font-light">Carefully crafted for your delight.</p>
      </div>

      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
        <div class="group relative overflow-hidden rounded-xl shadow-lg hover:shadow-2xl transition-all duration-500 transform hover:-translate-y-2 animate-fade-in-up" style="animation-delay: 0.1s;">
            <img src="https://images.unsplash.com/photo-1541167760496-1628856ab772?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Latte" class="w-full h-64 object-cover transform group-hover:scale-110 transition duration-700">
            <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black to-transparent p-6 text-white">
                <div class="flex justify-between items-end transform translate-y-0 group-hover:translate-y-0 transition-transform duration-300">
                    <div>
                        <h3 class="text-xl font-light group-hover:text-gold-500 transition-colors duration-300">Hazelnut Latte</h3>
                        <p class="text-sm opacity-80 font-light">Espresso, steamed milk, hazelnut syrup</p>
                    </div>
                    <span class="text-xl font-light text-gold-500 transform group-hover:scale-110 transition-transform duration-300">₱225</span>
                </div>
            </div>
        </div>

        <div class="group relative overflow-hidden rounded-xl shadow-lg hover:shadow-2xl transition-all duration-500 transform hover:-translate-y-2 animate-fade-in-up" style="animation-delay: 0.2s;">
            <img src="https://images.unsplash.com/photo-1461023058943-07fcbe16d735?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Cold Brew" class="w-full h-64 object-cover transform group-hover:scale-110 transition duration-700">
            <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black to-transparent p-6 text-white">
                <div class="flex justify-between items-end transform translate-y-0 group-hover:translate-y-0 transition-transform duration-300">
                    <div>
                        <h3 class="text-xl font-light group-hover:text-gold-500 transition-colors duration-300">Classic Cold Brew</h3>
                        <p class="text-sm opacity-80 font-light">Steeped for 18 hours, smooth finish</p>
                    </div>
                    <span class="text-xl font-light text-gold-500 transform group-hover:scale-110 transition-transform duration-300">₱250</span>
                </div>
            </div>
        </div>

        <div class="group relative overflow-hidden rounded-xl shadow-lg hover:shadow-2xl transition-all duration-500 transform hover:-translate-y-2 animate-fade-in-up" style="animation-delay: 0.3s;">
            <img src="https://images.unsplash.com/photo-1576618148400-f54bed99fcf8?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Cappuccino" class="w-full h-64 object-cover transform group-hover:scale-110 transition duration-700">
            <div class="absolute inset-0 bg-gradient-to-t from-black/90 via-black/50 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"></div>
            <div class="absolute bottom-0 left-0 right-0 bg-gradient-to-t from-black to-transparent p-6 text-white">
                <div class="flex justify-between items-end transform translate-y-0 group-hover:translate-y-0 transition-transform duration-300">
                    <div>
                        <h3 class="text-xl font-light group-hover:text-gold-500 transition-colors duration-300">Cappuccino</h3>
                        <p class="text-sm opacity-80 font-light">Double shot with extra foam</p>
                    </div>
                    <span class="text-xl font-light text-gold-500 transform group-hover:scale-110 transition-transform duration-300">₱200</span>
                </div>
            </div>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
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

.animate-fade-in-up {
  animation: fade-in-up 0.8s ease-out forwards;
  opacity: 0;
}
</style>