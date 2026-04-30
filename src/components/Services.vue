<template>
  <section id="services" class="bg-gray-50 py-20">
    <div class="max-w-7xl px-6 mx-auto text-center">

      <p
        class="text-purple-600 font-semibold uppercase tracking-[4px]"
        data-aos="fade-up"
      >
        Mes Services
      </p>

      <h2
        class="mt-3 text-4xl md:text-5xl font-extrabold text-gray-900"
        data-aos="fade-up"
        data-aos-delay="100"
      >
        Ce que je peux
        <span class="text-purple-600">réaliser</span>
      </h2>

      <p
        class="max-w-3xl mx-auto mt-6 text-lg text-gray-600"
        data-aos="fade-up"
        data-aos-delay="200"
      >
        Développement d’applications web modernes, sécurisées et performantes,
        avec une expertise en Full Stack, QA Testing, SEO technique
        et optimisation responsive.
      </p>

      <div class="grid gap-8 mt-16 sm:grid-cols-2 lg:grid-cols-4">

        <div
          class="service-card group"
          data-aos="zoom-in"
          data-aos-delay="100"
        >
          <div class="icon-box bg-purple-100 text-purple-600">
            <i class="fas fa-laptop-code"></i>
          </div>

          <h3 class="service-title">
            Développement Web
          </h3>

          <p class="service-description">
            Création d’applications web modernes et responsives
            avec Symfony, Laravel, Vue.js et React.js.
          </p>
        </div>

        <div
          class="service-card group"
          data-aos="zoom-in"
          data-aos-delay="200"
        >
          <div class="icon-box bg-blue-100 text-blue-600">
            <i class="fas fa-cogs"></i>
          </div>

          <h3 class="service-title">
            Développement Full Stack
          </h3>

          <p class="service-description">
            Analyse des besoins, conception, développement backend/frontend
            et mise en production d’applications complètes.
          </p>
        </div>

        <div
          class="service-card group"
          data-aos="zoom-in"
          data-aos-delay="300"
        >
          <div class="icon-box bg-green-100 text-green-600">
            <i class="fas fa-shield-alt"></i>
          </div>

          <h3 class="service-title">
            Sécurité & QA Testing
          </h3>

          <p class="service-description">
            Correction des vulnérabilités web,
            tests automatisés avec Selenium,
            Burp Suite et OWASP ZAP.
          </p>
        </div>

        <!-- Service 4 -->
        <div
          class="service-card group"
          data-aos="zoom-in"
          data-aos-delay="400"
        >
          <div class="icon-box bg-pink-100 text-pink-600">
            <i class="fas fa-rocket"></i>
          </div>

          <h3 class="service-title">
            SEO & Optimisation
          </h3>

          <p class="service-description">
            Optimisation SEO technique,
            amélioration des performances,
            responsive design et indexation Google.
          </p>
        </div>

      </div>

      <!-- Extra Info -->
      <div
        class="grid gap-6 mt-20 md:grid-cols-3"
        data-aos="fade-up"
        data-aos-delay="500"
      >

        <div class="info-box">
          <h3 class="info-number">2+</h3>
          <p class="info-text">Années d’expérience</p>
        </div>

        <div class="info-box">
          <h3 class="info-number">10+</h3>
          <p class="info-text">Projets réalisés</p>
        </div>

        <div class="info-box">
          <h3 class="info-number">Full Stack</h3>
          <p class="info-text">Frontend & Backend</p>
        </div>

      </div>

    </div>
  </section>
</template>

<script>
import AOS from "aos";
import "aos/dist/aos.css";

export default {
  name: "ServicesSection",

  mounted() {
    AOS.init({
      duration: 1000,
      once: true,
      easing: "ease-in-out",
    });
  },
};
</script>

<style scoped>
.service-card {
  background: white;
  padding: 32px 24px;
  border-radius: 24px;
  transition: all 0.4s ease;
  box-shadow: 0 5px 20px rgba(0,0,0,0.05);
}

.service-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 20px 40px rgba(0,0,0,0.08);
}

.icon-box {
  width: 70px;
  height: 70px;
  margin: auto;
  border-radius: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 30px;
  transition: 0.3s;
}

.group:hover .icon-box {
  transform: scale(1.1) rotate(5deg);
}

.service-title {
  margin-top: 24px;
  font-size: 22px;
  font-weight: 700;
  color: #111827;
}

.service-description {
  margin-top: 14px;
  color: #6b7280;
  line-height: 1.7;
}

.info-box {
  background: white;
  padding: 30px;
  border-radius: 20px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.05);
}

.info-number {
  font-size: 36px;
  font-weight: 800;
  color: #7c3aed;
}

.info-text {
  margin-top: 10px;
  color: #6b7280;
  font-size: 16px;
}
</style>