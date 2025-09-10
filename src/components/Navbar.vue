<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

const isFixed = ref(false);

const handleScroll = (): void => {
  isFixed.value = window.scrollY > 1000;
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <nav class="relative pt-3 brown-10">
    <div class="container mx-auto grid grid-cols-3 p-4 rounded-xl items-center bg-transparent ">
      <div><h1 class="text-3xl font-bold font-lobster ">Cake Bakery</h1></div>
      <div>
        <ul class="flex justify-center space-x-10 ">
          <li class="underline-from-center">Home</li>
          <li class="underline-from-center">About</li>
          <li class="underline-from-center">Contact</li>
        </ul>
      </div>
      <div class="flex justify-end">
        <div class="relative">
          <!-- Icon Search -->
          <span class="absolute inset-y-0 left-0 flex items-center pl-3 text-gray-400">
            <svg xmlns="http://www.w3.org/2000/svg" 
                class="h-5 w-5" 
                fill="none" 
                viewBox="0 0 24 24" 
                stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" 
                    d="M21 21l-4.35-4.35M11 19a8 8 0 100-16 8 8 0 000 16z" />
            </svg>
          </span>

          <input 
            type="text" 
            placeholder="Search..."
            class="pl-10 pr-4 py-2 w-64 bg-white rounded-2xl border border-gray-300 focus:border-amber-500 focus:ring focus:ring-amber-200 focus:ring-opacity-50 transition duration-300 ease-in-out"
          />
        </div>
      </div>

    </div>
  </nav>

  <Transition
    enter-active-class="transition duration-500 ease-in-out"
    enter-from-class="-translate-y-full opacity-0"
    enter-to-class="translate-y-0 opacity-100"
    leave-active-class="transition duration-500 ease-in-out"
    leave-from-class="translate-y-0 opacity-100"
    leave-to-class="-translate-y-full opacity-0"
  >
    <nav
      v-if="isFixed"
      class="fixed top-6 bg-transparent left-0 w-full z-50"
    >
      <div class="container mx-auto grid grid-cols-3 p-4 rounded-xl items-center bg-amber-600 shadow-2xl">
        <div><h1 class="text-3xl font-bold text-white">Cake Bakery</h1></div>
        <div>
          <ul class="flex justify-center space-x-10 text-white">
            <li class="hover:underline cursor-pointer">Home</li>
            <li class="hover:underline cursor-pointer">About</li>
            <li class="hover:underline cursor-pointer">Contact</li>
          </ul>
        </div>
        <div class="flex justify-end">
          <button class="bg-white text-blue-500 px-4 py-2 rounded hover:bg-gray-200">Login</button>
        </div>
      </div>
    </nav>
  </Transition>

</template>
