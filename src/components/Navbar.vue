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
  <nav class="relative pt-6 brown-10">
    <div class="container mx-auto grid grid-cols-3 p-4 rounded-xl items-center bg-transparent shadow-2xl">
      <div><h1 class="text-3xl font-bold lobster-regular ">Cake Bakery</h1></div>
      <div>
        <ul class="flex justify-center space-x-10 ">
          <li class="underline-from-center">Home</li>
          <li class="underline-from-center">About</li>
          <li class="underline-from-center">Contact</li>
        </ul>
      </div>
      <div class="flex justify-end">
        <button class="bg-white text-blue-500 px-4 py-2 rounded hover:bg-gray-200">Login</button>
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
      class="fixed top-0 left-0 w-full z-50 bg-amber-600 shadow-lg"
    >
      <div class="container mx-auto grid grid-cols-3 p-4 rounded-xl items-center">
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
