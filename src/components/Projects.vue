<template>
  <section
    id="projects"
    class="py-20 bg-white text-gray-900"
  >
    <div class="max-w-7xl px-6 mx-auto">

      <div class="text-center mb-16" data-aos="fade-up">

        <p class="text-purple-600 uppercase tracking-[4px] font-semibold">
          Mes Réalisations
        </p>

        <h2 class="mt-3 text-4xl md:text-5xl font-extrabold">
          Mes
          <span class="text-purple-600">
            Projets
          </span>
        </h2>

        <p class="mt-5 text-lg text-gray-500 max-w-3xl mx-auto">
          Quelques projets développés durant mon parcours professionnel
          et académique en développement web et mobile.
        </p>

      </div>

      <div class="grid gap-10 md:grid-cols-2">

        <div
          v-for="(project, index) in projects"
          :key="index"
          class="project-card"
          data-aos="zoom-in"
          :data-aos-delay="index * 150"
        >

          <div class="relative overflow-hidden">

            <img
              :src="project.image"
              class="w-full h-64 object-cover project-image"
            />

            <span class="project-badge">
              {{ project.badge }}
            </span>

          </div>

          <div class="p-7">

            <h3 class="text-2xl font-bold text-gray-900">
              {{ project.title }}
            </h3>

            <p class="mt-4 text-gray-600 leading-relaxed">
              {{ project.description }}
            </p>

            <div class="flex flex-wrap gap-2 mt-6">

              <span
                v-for="(tech, i) in project.technologies"
                :key="i"
                class="tech-tag"
              >
                {{ tech }}
              </span>

            </div>

            <div class="flex gap-4 mt-8">

              <button
                @click="openGallery(project)"
                class="btn-primary"
              >
                Voir le projet
              </button>

              <button
                class="btn-secondary"
              >
                Détails
              </button>

            </div>

          </div>

        </div>

      </div>

    </div>

    <div
      v-if="selectedProject"
      class="fixed inset-0 bg-black/90 flex items-center justify-center z-50 px-4"
    >

      <div
        class="bg-white rounded-3xl max-w-5xl w-full p-6 relative"
      >

        <button
          @click="closeGallery"
          class="absolute top-5 right-5 text-2xl text-gray-700 hover:text-red-500"
        >
          ✖
        </button>

        <h3 class="text-3xl font-bold text-center mb-6">
          {{ selectedProject.title }}
        </h3>

        <div class="relative flex items-center justify-center">

          <button
            @click="prevImage"
            class="slider-btn left-3"
          >
            ❮
          </button>

          <img
            :src="selectedProject.images[currentImageIndex]"
            class="w-full max-h-[600px] object-contain rounded-2xl"
          />

          <button
            @click="nextImage"
            class="slider-btn right-3"
          >
            ❯
          </button>

        </div>

        <p class="mt-5 text-center text-gray-500">
          {{ currentImageIndex + 1 }}
          /
          {{ selectedProject.images.length }}
        </p>

      </div>

    </div>

  </section>
</template>

<script>
import AOS from "aos";
import "aos/dist/aos.css";

// IMPORT IMAGE LOCALE
import demat1 from "../assets/images/demat/demat1.png";
import demat2 from "../assets/images/demat/demat2.png";
import demat3 from "../assets/images/demat/demat3.png";
import demat4 from "../assets/images/demat/demat4.png";    

export default {
  name: "ProjectsSection",

  data() {
    return {
      selectedProject: null,
      currentImageIndex: 0,

      projects: [
        {
          title: "Plateforme Administrative Tourisme",

          description:
            "Développement d’une application web pour la gestion des procédures administratives liées aux agréments touristiques au Ministère du Tourisme Madagascar.",

          image:
            "https://images.unsplash.com/photo-1516321318423-f06f85e504b3",

          badge: "Symfony Project",

          technologies: [
            "Symfony",
            "PHP",
            "MySQL",
            "Bootstrap",
          ],

          images: [
            demat1,
            "https://images.unsplash.com/photo-1498050108023-c5249f4df085",
            "https://images.unsplash.com/photo-1461749280684-dccba630e2f6",
          ],
        },

        {
          title: "ComptaPacher",

          description:
            "Application web de gestion comptable développée avec PHP et Symfony permettant la gestion financière et administrative.",

          image:
            "https://images.unsplash.com/photo-1554224155-6726b3ff858f",

          badge: "Gestion Comptable",

          technologies: [
            "PHP",
            "Symfony",
            "MySQL",
            "JavaScript",
          ],

          images: [
            "https://images.unsplash.com/photo-1554224155-6726b3ff858f",
            "https://images.unsplash.com/photo-1454165804606-c3d57bc86b40",
            "https://images.unsplash.com/photo-1556740749-887f6717d7e4",
          ],
        },

        {
          title: "Application Mobile Enquête Clientèle",

          description:
            "Application mobile développée pour la Caisse d’Epargne de Madagascar permettant de réaliser des enquêtes clientèle.",

          image:
            "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c",

          badge: "Mobile App",

          technologies: [
            "Flutter",
            "Dart",
            "SQLite",
          ],

          images: [
            "https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c",
            "https://images.unsplash.com/photo-1498050108023-c5249f4df085",
            "https://images.unsplash.com/photo-1488590528505-98d2b5aba04b",
          ],
        },

        {
          title: "Projet E-Commerce",

          description:
            "Développement d’un module e-commerce avec gestion des candidatures, optimisation responsive design et amélioration SEO.",

          image:
            "https://images.unsplash.com/photo-1556742049-0cfed4f6a45d",

          badge: "E-Commerce",

          technologies: [
            "Symfony",
            "PHP",
            "MySQL",
            "React.js",
          ],

          images: [
            demat1,
            demat2,
            demat3,
            demat4,
           
          ],
        },
      ],
    };
  },

  methods: {
    openGallery(project) {
      this.selectedProject = project;
      this.currentImageIndex = 0;
    },

    closeGallery() {
      this.selectedProject = null;
    },

    nextImage() {
      if (
        this.currentImageIndex <
        this.selectedProject.images.length - 1
      ) {
        this.currentImageIndex++;
      } else {
        this.currentImageIndex = 0;
      }
    },

    prevImage() {
      if (this.currentImageIndex > 0) {
        this.currentImageIndex--;
      } else {
        this.currentImageIndex =
          this.selectedProject.images.length - 1;
      }
    },
  },

  mounted() {
    AOS.init({
      duration: 1000,
      once: true,
    });
  },
};
</script>

<style scoped>
.project-card {
  background: white;
  border-radius: 28px;
  overflow: hidden;
  box-shadow: 0 10px 40px rgba(0,0,0,0.06);
  transition: 0.4s;
}

.project-card:hover {
  transform: translateY(-10px);
}

.project-image {
  transition: 0.5s;
}

.project-card:hover .project-image {
  transform: scale(1.08);
}

.project-badge {
  position: absolute;
  top: 16px;
  right: 16px;
  background: #7c3aed;
  color: white;
  padding: 8px 14px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 600;
}

.tech-tag {
  padding: 8px 14px;
  background: #f3f4f6;
  border-radius: 9999px;
  font-size: 13px;
  color: #374151;
}

.btn-primary {
  padding: 12px 22px;
  background: #7c3aed;
  color: white;
  border-radius: 14px;
  font-weight: 600;
  transition: 0.3s;
}

.btn-primary:hover {
  background: #6d28d9;
}

.btn-secondary {
  padding: 12px 22px;
  border: 1px solid #7c3aed;
  color: #7c3aed;
  border-radius: 14px;
  font-weight: 600;
  transition: 0.3s;
}

.btn-secondary:hover {
  background: #7c3aed;
  color: white;
}

.slider-btn {
  position: absolute;
  background: rgba(0,0,0,0.7);
  color: white;
  width: 50px;
  height: 50px;
  border-radius: 9999px;
  font-size: 24px;
  transition: 0.3s;
}

.slider-btn:hover {
  background: #7c3aed;
}
</style>