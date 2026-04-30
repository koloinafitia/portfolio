<template>
  <section id="about" class="py-20 bg-white">
    <div class="max-w-7xl px-6 mx-auto">

      <div class="grid items-center gap-14 lg:grid-cols-2">

        <!-- Images -->
        <div
          class="relative grid grid-cols-2 gap-4"
          data-aos="fade-right"
        >

          <!-- Image 1 -->
          <div class="relative overflow-hidden rounded-2xl">
            <img
              src="https://images.unsplash.com/photo-1498050108023-c5249f4df085"
              class="object-cover w-full h-48 transition duration-500 hover:scale-110"
              alt="Developer"
            />
            <span class="badge">Full Stack</span>
          </div>

          <!-- Image 2 -->
          <div class="relative overflow-hidden rounded-2xl mt-10">
            <img
              src="https://images.unsplash.com/photo-1555066931-4365d14bab8c"
              class="object-cover w-full h-48 transition duration-500 hover:scale-110"
              alt="Coding"
            />
            <span class="badge">Symfony</span>
          </div>

          <!-- Image 3 -->
          <div class="relative overflow-hidden rounded-2xl">
            <img
              src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3"
              class="object-cover w-full h-48 transition duration-500 hover:scale-110"
              alt="QA Tester"
            />
            <span class="badge">QA Tester</span>
          </div>

          <!-- Image 4 -->
          <div class="relative overflow-hidden rounded-2xl mt-10">
            <img
              src="https://images.unsplash.com/photo-1461749280684-dccba630e2f6"
              class="object-cover w-full h-48 transition duration-500 hover:scale-110"
              alt="Team Work"
            />
            <span class="badge">Team Lead</span>
          </div>

          <!-- Experience -->
          <div
            class="absolute -bottom-8 left-1/2 -translate-x-1/2 bg-purple-600 text-white px-8 py-4 rounded-2xl shadow-xl font-bold text-lg"
            data-aos="zoom-in"
          >
            2+ Ans d’expérience
          </div>
        </div>

        <!-- Content -->
        <div data-aos="fade-left">

          <p class="text-purple-600 font-semibold uppercase tracking-[4px]">
            About Me
          </p>

          <h2 class="mt-3 text-4xl md:text-5xl font-extrabold text-gray-900 leading-tight">
            Développeuse Web
            <span class="text-purple-600">Full Stack</span>
          </h2>

          <h3 class="mt-4 text-xl font-semibold text-gray-700">
            Lead Développeuse Web & QA Tester
          </h3>

          <p class="mt-6 text-gray-600 leading-relaxed text-lg">
            Développeuse Web Full Stack passionnée avec plus de
            <span class="font-semibold text-purple-600">
              2 ans d’expérience
            </span>,
            spécialisée dans la conception et le développement
            d’applications web performantes et sécurisées.

            J’interviens sur des projets complets allant de l’analyse des
            besoins jusqu’à la mise en production, tout en assurant
            l’optimisation SEO, le responsive design et les tests
            automatisés.
          </p>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-6 mt-10">

            <div class="skill-box">
              <span class="icon"><i class="fas fa-laptop-code"></i></span>

              <div>
                <h4 class="title">Frontend</h4>

                <p class="description">
                  Vue.js, React.js, JavaScript,
                  Tailwind CSS, Bootstrap
                </p>
              </div>
            </div>

            <div class="skill-box">
              <span class="icon"><i class="fas fa-cogs"></i></span>

              <div>
                <h4 class="title">Backend</h4>

                <p class="description">
                  Symfony, Laravel, PHP,
                  Python, REST API
                </p>
              </div>
            </div>

            <div class="skill-box">
              <span class="icon"><i class="fas fa-database"></i></span>

              <div>
                <h4 class="title">Database</h4>

                <p class="description">
                  MySQL, PostgreSQL,
                  SQLite
                </p>
              </div>
            </div>

            <div class="skill-box">
              <span class="icon"><i class="fas fa-tools"></i></span>

              <div>
                <h4 class="title">Tools & QA</h4>

                <p class="description">
                  Selenium, TestNG, GitHub,
                  GitLab, Linux
                </p>
              </div>
            </div>

          </div>

          <div class="flex flex-wrap gap-4 mt-10">

            <a
              href="#projects"
              class="px-7 py-3 font-medium text-white bg-purple-600 rounded-xl shadow-lg hover:bg-purple-700 transition"
            >
              Voir mes projets
            </a>

            <a
              href="#contact"
              class="px-7 py-3 font-medium text-purple-600 border border-purple-600 rounded-xl hover:bg-purple-600 hover:text-white transition"
            >
              Contactez-moi
            </a>

          </div>

        </div>

      </div>
    </div>
  </section>
</template>

<script>
import AOS from "aos";
import "aos/dist/aos.css";

export default {
  name: "AboutSection",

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
.badge {
  position: absolute;
  top: 12px;
  right: 12px;
  background: #7c3aed;
  color: white;
  font-size: 12px;
  padding: 6px 12px;
  border-radius: 9999px;
  font-weight: 600;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.icon {
  font-size: 24px;
}

.skill-box {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  padding: 18px;
  border-radius: 16px;
  background: #f9fafb;
  transition: 0.3s;
}

.skill-box:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.08);
}

.title {
  font-weight: 700;
  color: #111827;
}

.description {
  font-size: 14px;
  color: #6b7280;
  margin-top: 4px;
}
</style>