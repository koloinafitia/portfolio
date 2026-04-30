<template>
  <footer class="bg-gray-950 text-gray-300">

    <div class="max-w-7xl mx-auto px-6 py-14">

      <!-- Top -->
      <div class="flex flex-col md:flex-row items-center justify-between gap-10">

        <!-- Left -->
        <div class="text-center md:text-left">

          <h2 class="text-3xl font-extrabold text-white">
            Koloina
            <!-- <span class="text-purple-500">Dev</span> -->
          </h2>

          <p class="mt-4 max-w-md text-gray-400 leading-relaxed">
            Développeuse Web Full Stack spécialisée en création
            d’applications modernes, performantes et sécurisées.
          </p>

        </div>

        <!-- Navigation -->
        <div class="flex flex-wrap justify-center gap-6 text-sm font-medium">

          <a
            href="#home"
            class="footer-link"
          >
            Accueil
          </a>

          <a
            href="#about"
            class="footer-link"
          >
            À propos
          </a>

          <a
            href="#skills"
            class="footer-link"
          >
            Compétences
          </a>

          <a
            href="#projects"
            class="footer-link"
          >
            Projets
          </a>

          <a
            href="#contact"
            class="footer-link"
          >
            Contact
          </a>

        </div>

      </div>

      <!-- Social -->
      <div class="flex justify-center gap-5 mt-10">

        <!-- Github -->
        <a
          href="#"
          class="social-icon"
        >
         <i class="fab fa-linkedin"></i>
        </a>

        <!-- Linkedin -->
        <a
          href="#"
          class="social-icon"
        >
          <i class="fab fa-linkedin-in"></i>
        </a>

        <!-- Email -->
        <a
          href="mailto:koloinaratovo79@gmail.com"
          class="social-icon"
        >
          <i class="fas fa-envelope"></i>
        </a>

      </div>

      <!-- Bottom -->
      <div class="border-t border-white/10 mt-10 pt-6 text-center">

        <p class="text-sm text-gray-500">
          © {{ currentYear }}
          <span class="text-white font-medium">
            Koloina Ratovonjanahary
          </span>
          — Tous droits réservés.
        </p>

      </div>

    </div>

  </footer>
</template>

<script setup>
const currentYear = new Date().getFullYear();
</script>

<style scoped>
.footer-link {
  color: #9ca3af;
  transition: 0.3s;
}

.footer-link:hover {
  color: #a855f7;
}

.social-icon {
  width: 48px;
  height: 48px;
  border-radius: 9999px;
  background: rgba(255,255,255,0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #d1d5db;
  font-size: 18px;
  transition: 0.3s;
}

.social-icon:hover {
  background: #7c3aed;
  color: white;
  transform: translateY(-4px);
}
</style>