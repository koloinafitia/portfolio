<template>
  <section id="skills" class="bg-gray-900 py-20">

    <div class="max-w-7xl px-6 mx-auto">

      <div class="text-center mb-16" data-aos="fade-up">

        <p class="text-purple-400 uppercase tracking-[4px] font-semibold">
          Mon Profil
        </p>

        <h2 class="mt-3 text-4xl md:text-5xl font-extrabold text-white">
          Compétences &
          <span class="text-purple-400">
            Expériences
          </span>
        </h2>

        <p class="mt-5 text-lg text-gray-400 max-w-3xl mx-auto">
          Développeuse Web Full Stack spécialisée en développement web,
          sécurité applicative, QA Testing et optimisation d’applications modernes.
        </p>

      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-16">


        <div>

          <h3 class="section-title">
            Compétences Techniques
          </h3>

          <div class="space-y-6">

            <div
              v-for="(skill, index) in skills"
              :key="index"
            >
            
              <div class="flex justify-between mb-2">
                <span class="text-white font-medium">
                  {{ skill.name }}
                </span>

                <span class="text-purple-400 font-semibold">
                  {{ skill.percentage }}
                </span>
              </div>

              <div class="w-full h-3 bg-gray-800 rounded-full overflow-hidden">

                <div
                  class="h-3 rounded-full transition-all duration-1000"
                  :class="skill.color"
                  :style="{ width: skill.percentage }"
                ></div>

              </div>
            </div>

          </div>

          <div class="mt-14">

            <h3 class="section-title">
              Technologies & Outils
            </h3>

            <div class="flex flex-wrap gap-3 mt-6">

              <span
                v-for="(tech, index) in techStack"
                :key="index"
                class="tech-badge"
              >
                {{ tech }}
              </span>

            </div>
          </div>

        </div>

        <div>

          <h3 class="section-title">
            Parcours Professionnel
          </h3>

          <div class="space-y-8">

            <article
              v-for="(job, index) in jobs"
              :key="index"
              class="experience-card"
              data-aos="fade-up"
              :data-aos-delay="index * 150"
            >

              <div class="flex items-start gap-4">

            
                <div class="timeline-dot"></div>

                <div>

                  <h4 class="text-xl font-bold text-white">
                    {{ job.title }}
                  </h4>

                  <p class="mt-1 text-purple-400 font-medium">
                    {{ job.company }}
                  </p>

                  <p class="text-sm text-gray-500">
                    {{ job.period }}
                  </p>

                  <p class="mt-4 leading-relaxed text-gray-400">
                    {{ job.description }}
                  </p>

                </div>

              </div>

            </article>

          </div>

        </div>

      </div>

    </div>
  </section>
</template>

<script>
export default {
  name: "SkillsExperienceSection",

  data() {
    return {

      skills: [
        {
          name: "Frontend Development",
          percentage: "90%",
          color: "bg-purple-500"
        },
        {
          name: "Backend Development",
          percentage: "88%",
          color: "bg-purple-600"
        },
        {
          name: "QA Testing & Security",
          percentage: "85%",
          color: "bg-pink-500"
        },
        {
          name: "Responsive Design",
          percentage: "92%",
          color: "bg-blue-500"
        },
        {
          name: "SEO Technique",
          percentage: "80%",
          color: "bg-green-500"
        }
      ],

      techStack: [
        "Vue.js",
        "React.js",
        "Symfony",
        "Laravel",
        "PHP",
        "Python",
        "JavaScript",
        "Tailwind CSS",
        "Bootstrap",
        "MySQL",
        "PostgreSQL",
        "GitHub",
        "GitLab",
        "Linux",
        "Selenium",
        "TestNG",
        "OWASP ZAP",
        "Burp Suite"
      ],

      jobs: [

        {
          title: "Lead Développeuse Web & QA Tester",
          company: "RITEC TANA",
          period: "Octobre 2023 – Décembre 2025",

          description:
            "Encadrement technique d’une équipe de développeurs et développement d’applications web BPO de bout en bout avec Symfony, PHP et MySQL. Mise en place de tests automatisés, sécurisation des applications et optimisation SEO technique."
        },

        {
          title: "Stage Développeuse Web",
          company: "Ministère du Tourisme Madagascar",
          period: "Août 2022 – Janvier 2023",

          description:
            "Conception et développement d’une application web dédiée à la gestion des procédures administratives pour les agréments touristiques avec Symfony, PHP et MySQL."
        },

        {
          title: "Stage Développeuse Mobile",
          company: "Caisse d’Epargne de Madagascar",
          period: "Octobre 2019 – Janvier 2020",

          description:
            "Développement d’une application mobile d’enquête clientèle avec Flutter, Dart et SQLite."
        }

      ]
    };
  }
};
</script>

<style scoped>
.section-title {
  font-size: 24px;
  font-weight: 700;
  color: white;
  margin-bottom: 28px;
}

.tech-badge {
  padding: 10px 18px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 9999px;
  color: #d1d5db;
  font-size: 14px;
  transition: 0.3s;
}

.tech-badge:hover {
  background: #7c3aed;
  color: white;
  transform: translateY(-3px);
}

.experience-card {
  background: rgba(255,255,255,0.03);
  border: 1px solid rgba(255,255,255,0.05);
  padding: 28px;
  border-radius: 20px;
  transition: 0.4s;
}

.experience-card:hover {
  transform: translateY(-6px);
  border-color: rgba(124,58,237,0.5);
  box-shadow: 0 10px 30px rgba(124,58,237,0.15);
}

.timeline-dot {
  width: 16px;
  height: 16px;
  border-radius: 9999px;
  background: #7c3aed;
  margin-top: 10px;
  flex-shrink: 0;
  box-shadow: 0 0 15px rgba(124,58,237,0.8);
}
</style>