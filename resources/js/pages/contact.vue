<template>
  <div class="min-h-[80vh] flex items-center justify-center py-16 px-4 bg-gradient-to-b from-white to-gray-50">
    <div class="w-full max-w-lg bg-white p-8 rounded-2xl shadow-2xl border border-gray-100 animate-fade-in-up hover:shadow-3xl transition-all duration-500">
        <div class="text-center mb-8">
            <h1 class="text-3xl font-serif font-light text-coffee-900">Get in Touch</h1>
            <p class="text-gray-500 font-light">We'd love to hear from you</p>
        </div>

        <form @submit.prevent="submitForm" class="space-y-6">
            <div class="transform transition-all duration-300 hover:scale-[1.02]">
                <label class="block text-sm font-light text-gray-700 mb-2">Full Name</label>
                <input v-model="form.name" type="text" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-gold-500 bg-gray-50 transition-all duration-300 focus:border-gold-500 font-light" placeholder="John Doe">
            </div>

            <div class="transform transition-all duration-300 hover:scale-[1.02]">
                <label class="block text-sm font-light text-gray-700 mb-2">Email Address</label>
                <input v-model="form.email" type="email" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-gold-500 bg-gray-50 transition-all duration-300 focus:border-gold-500 font-light" placeholder="john@example.com">
            </div>

            <div class="transform transition-all duration-300 hover:scale-[1.02]">
                <label class="block text-sm font-light text-gray-700 mb-2">Message</label>
                <textarea v-model="form.message" class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-gold-500 bg-gray-50 h-32 transition-all duration-300 focus:border-gold-500 font-light resize-none" placeholder="Tell us about your experience..."></textarea>
            </div>

            <button type="submit" :disabled="isSubmitting" class="w-full bg-coffee-900 text-white font-light py-4 rounded-lg hover:bg-gold-600 transition-all duration-300 shadow-md hover:shadow-xl hover:scale-105 transform disabled:opacity-50 disabled:cursor-not-allowed disabled:hover:scale-100">
                {{ isSubmitting ? 'Sending...' : 'Send Message' }}
            </button>
        </form>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const form = ref({
    name: '',
    email: '',
    message: ''
})

const isSubmitting = ref(false)

const submitForm = async () => {
    if (!form.value.name || !form.value.email || !form.value.message) {
        alert("Please fill in all fields");
        return;
    }

    isSubmitting.value = true;

    try {
        const response = await fetch('/api/contact', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'X-CSRF-TOKEN': document.querySelector('meta[name="csrf-token"]')?.content
            },
            body: JSON.stringify(form.value)
        });

        if (response.ok) {
            alert("Thank you for contacting Rima's Cafe! We will get back to you shortly.");
            form.value = { name: '', email: '', message: '' };
        } else {
            alert("Something went wrong. Please try again.");
        }
    } catch (error) {
        console.error('Error:', error);
        alert("Failed to send message. Please try again.");
    } finally {
        isSubmitting.value = false;
    }
}
</script>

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