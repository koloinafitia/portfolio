<script setup>
import { ref } from 'vue';

const Menu = ref([
  { name: 'Accueil', href: '#home' },
  { name: 'Services', href: '#services' },
  { name: 'À propos', href: '#about' },
  { name: 'Compétences', href: '#skills' },
  { name: 'Projets', href: '#projects' },
  { name: 'Contact', href: '#contact' }
]);

const isMenuOpen = ref(false);

const scrollToSection = (href) => {
  isMenuOpen.value = false;

  const section = document.querySelector(href);

  if (section) {
    section.scrollIntoView({
      behavior: 'smooth'
    });
  }
};
</script>

<template>
  <nav class="fixed top-0 left-0 w-full z-50 bg-gray-900/95 backdrop-blur-md shadow-lg">

    <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">

      <div class="relative flex h-16 items-center justify-between">

        <div class="absolute inset-y-0 left-0 flex items-center sm:hidden">

          <button
            @click="isMenuOpen = !isMenuOpen"
            type="button"
            class="inline-flex items-center justify-center rounded-md p-2 text-gray-400 hover:bg-white/10 hover:text-white transition"
          >
            <svg
              v-if="!isMenuOpen"
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>

            <svg
              v-else
              xmlns="http://www.w3.org/2000/svg"
              class="h-6 w-6"
              fill="none"
              viewBox="0 0 24 24"
              stroke="currentColor"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M6 18L18 6M6 6l12 12"
              />
            </svg>

          </button>

        </div>

        <div class="flex flex-1 items-center justify-between">

          <div class="flex items-center">
            <h1 class="text-white text-2xl font-bold tracking-wide">
              Koloina
              <!-- <span class="text-purple-400">
                Dev
              </span> -->
            </h1>
          </div>

          <div class="hidden sm:flex sm:items-center">

            <div class="flex space-x-2">

              <a
                v-for="item in Menu"
                :key="item.name"
                href="#"
                @click.prevent="scrollToSection(item.href)"
                class="rounded-xl px-4 py-2 text-sm font-medium text-gray-300 hover:bg-purple-500/20 hover:text-purple-400 transition duration-300"
              >
                {{ item.name }}
              </a>

            </div>

          </div>

        </div>

      </div>

    </div>

    <div
      v-show="isMenuOpen"
      class="sm:hidden border-t border-white/10 bg-gray-900"
    >

      <div class="space-y-1 px-3 pt-3 pb-4">

        <a
          v-for="item in Menu"
          :key="item.name"
          href="#"
          @click.prevent="scrollToSection(item.href)"
          class="block rounded-xl px-4 py-3 text-base font-medium text-gray-300 hover:bg-purple-500/20 hover:text-purple-400 transition"
        >
          {{ item.name }}
        </a>

      </div>

    </div>

  </nav>
</template>