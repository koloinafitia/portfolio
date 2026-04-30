<script setup>
const scrollToSection = (href) => {
  const section = document.querySelector(href);

  if (section) {
    section.scrollIntoView({
      behavior: 'smooth'
    });
  }
};
</script>

<template>
  <section
    id="home"
    class="min-h-screen bg-gradient-to-b from-gray-950 via-gray-900 to-gray-950 flex items-center justify-center px-6 relative overflow-hidden"
  >

    <div class="absolute top-20 left-10 w-72 h-72 bg-purple-600/20 rounded-full blur-3xl"></div>
    <div class="absolute bottom-10 right-10 w-80 h-80 bg-pink-500/10 rounded-full blur-3xl"></div>

    <div class="max-w-4xl text-center relative z-10">

      <p class="text-purple-400 font-semibold tracking-[4px] uppercase mb-5">
        Bonjour, je suis
      </p>

      <h1 class="text-5xl md:text-7xl font-extrabold text-white leading-tight">
        Koloina
        <span class="text-purple-500">
          RATOVONJANAHARY
        </span>
      </h1>

      <h2 class="mt-6 text-2xl md:text-3xl font-semibold text-gray-300">
        Développeuse Web
        <span class="text-purple-400">
          Full Stack
        </span>
      </h2>

      <p class="mt-8 text-lg md:text-xl text-gray-400 leading-relaxed max-w-3xl mx-auto">

        Passionnée par la création d’applications web modernes,
        performantes et sécurisées.

        Avec plus de
        <span class="text-purple-400 font-semibold">
          2 ans d’expérience
        </span>,
        j’accompagne les entreprises dans le développement
        de solutions digitales adaptées à leurs besoins.

      </p>

      <div class="mt-12 flex flex-col sm:flex-row justify-center gap-5">

        <button
          @click="scrollToSection('#projects')"
          class="px-8 py-4 rounded-2xl bg-purple-600 text-white font-semibold shadow-lg hover:bg-purple-700 hover:scale-105 transition duration-300"
        >
          Voir mes projets
        </button>

        <button
          @click="scrollToSection('#contact')"
          class="px-8 py-4 rounded-2xl border border-purple-500 text-purple-400 font-semibold hover:bg-purple-500 hover:text-white transition duration-300"
        >
          Me contacter
        </button>

      </div>

    </div>

  </section>
</template>