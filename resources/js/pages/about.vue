<template>
  <div class="py-20 bg-gradient-to-b from-white to-gray-50">
    <div class="max-w-6xl mx-auto px-4 flex flex-col md:flex-row items-center gap-12">
        <div class="w-full md:w-1/2 animate-fade-in-up">
            <img src="https://images.unsplash.com/photo-1442975631115-c4f7b05b8a2c?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80" alt="Cafe Interior" class="rounded-lg shadow-2xl rotate-2 hover:rotate-0 transition-all duration-500 hover:scale-105 transform">
        </div>

        <div class="w-full md:w-1/2 animate-fade-in-up" style="animation-delay: 0.2s;">
            <h4 class="text-gold-600 font-light uppercase tracking-widest mb-2">Our Story</h4>
            <h1 class="text-4xl font-serif font-light text-coffee-900 mb-6">Brewing Passion Since 2025</h1>
            
            <p class="text-gray-600 leading-relaxed mb-6 font-light">
                <span class="font-light">Rima's Cafe</span> started as a simple idea: to create a space where time slows down. We wanted a place where the noise of the city fades away, replaced by the aroma of freshly ground beans and jazz music.
            </p>
            <p class="text-gray-600 leading-relaxed mb-6 font-light">
                Rima, our founder, traveled to over 15 countries to select the perfect blend of beans. Every cup served here is a result of that journey. We are more than just a coffee shop; we are a community hub.
            </p>

            <div class="border-l-4 border-gold-500 pl-4 italic text-coffee-800 font-light transform hover:translate-x-2 transition-transform duration-300">
                "Coffee is a language in itself." - Jackie Chan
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