<template>
  <section
    id="contact"
    class="py-20 bg-gray-950 text-white"
  >

    <div class="max-w-7xl px-6 mx-auto">

      <div
        class="text-center mb-16"
        data-aos="fade-up"
      >

        <p class="text-purple-400 uppercase tracking-[4px] font-semibold">
          Contact
        </p>

        <h2 class="mt-3 text-4xl md:text-5xl font-extrabold">
          Parlons de votre
          <span class="text-purple-400">
            projet
          </span>
        </h2>

        <p class="mt-5 text-lg text-gray-400 max-w-3xl mx-auto">
          Disponible pour des projets web, collaborations
          ou opportunités professionnelles.
        </p>

      </div>

      <div class="grid grid-cols-1 lg:grid-cols-2 gap-14 items-start">

        <div data-aos="fade-right">

          <h3 class="text-2xl font-bold mb-8">
            Informations de contact
          </h3>

          <div class="space-y-6">

            <div class="contact-card">

              <div class="contact-icon">
                <i class="fas fa-phone"></i>
              </div>

              <div>
                <h4 class="contact-title">
                  Téléphone
                </h4>

                <p class="contact-text">
                  033 73 128 63
                </p>

                <p class="contact-text">
                  034 32 253 16
                </p>
              </div>

            </div>

            <div class="contact-card">

              <div class="contact-icon">
                <i class="fas fa-envelope"></i>
              </div>

              <div>
                <h4 class="contact-title">
                  Email
                </h4>

                <p class="contact-text">
                  koloinaratovo79@gmail.com
                </p>
              </div>

            </div>

          
            <div class="contact-card">

              <div class="contact-icon">
                <i class="fas fa-map-marker-alt"></i>
              </div>

              <div>
                <h4 class="contact-title">
                  Adresse
                </h4>

                <p class="contact-text">
                  Bloc 53 B2 CU Ambohipo,
                  Antananarivo 101,
                  Madagascar
                </p>
              </div>

            </div>

          </div>

          <!-- Social -->
          <div class="mt-10">

            <h4 class="text-lg font-semibold mb-4">
              Réseaux sociaux
            </h4>

            <div class="flex gap-4">

              <a
                href="#"
                class="social-link"
              >
                <i class="fab fa-github"></i>
              </a>

              <a
                href="#"
                class="social-link"
              >
                <i class="fab fa-linkedin-in"></i>
              </a>

              <a
                href="mailto:koloinaratovo79@gmail.com"
                class="social-link"
              >
                <i class="fas fa-envelope"></i>
              </a>

            </div>

          </div>

        </div>

        <!-- Contact Form -->
        <div
          class="bg-white/5 border border-white/10 rounded-3xl p-8 backdrop-blur-md"
          data-aos="fade-left"
        >

          <form class="space-y-6">

            <!-- Name -->
            <div>

              <label class="block mb-2 text-sm font-medium text-gray-300">
                Nom complet
              </label>

              <input
                type="text"
                placeholder="Votre nom"
                class="input-style"
              />

            </div>

            <div>

              <label class="block mb-2 text-sm font-medium text-gray-300">
                Adresse email
              </label>

              <input
                type="email"
                placeholder="Votre email"
                class="input-style"
              />

            </div>

            <!-- Subject -->
            <div>

              <label class="block mb-2 text-sm font-medium text-gray-300">
                Sujet
              </label>

              <input
                type="text"
                placeholder="Sujet du message"
                class="input-style"
              />

            </div>

            <div>

              <label class="block mb-2 text-sm font-medium text-gray-300">
                Message
              </label>

              <textarea
                rows="5"
                placeholder="Votre message..."
                class="input-style resize-none"
              ></textarea>

            </div>

            <button
              type="submit"
              class="w-full py-4 rounded-2xl bg-purple-600 hover:bg-purple-700 transition font-semibold text-white shadow-lg"
            >
              Envoyer le message
            </button>

          </form>

        </div>

      </div>

    </div>

  </section>
</template>

<script>
import AOS from "aos";
import "aos/dist/aos.css";

export default {
  name: "ContactSection",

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
.contact-card {
  display: flex;
  align-items: flex-start;
  gap: 18px;
  padding: 20px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(255,255,255,0.06);
  border-radius: 20px;
  transition: 0.3s;
}

.contact-card:hover {
  transform: translateY(-5px);
  border-color: rgba(168,85,247,0.4);
}

.contact-icon {
  width: 55px;
  height: 55px;
  border-radius: 18px;
  background: rgba(168,85,247,0.15);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
}

.contact-title {
  font-size: 18px;
  font-weight: 700;
  color: white;
}

.contact-text {
  margin-top: 4px;
  color: #9ca3af;
  line-height: 1.6;
}

.input-style {
  width: 100%;
  padding: 14px 18px;
  border-radius: 16px;
  background: rgba(255,255,255,0.05);
  border: 1px solid rgba(255,255,255,0.08);
  color: white;
  outline: none;
  transition: 0.3s;
}

.input-style:focus {
  border-color: #a855f7;
  box-shadow: 0 0 0 4px rgba(168,85,247,0.15);
}

.social-link {
  width: 50px;
  height: 50px;
  border-radius: 9999px;
  background: rgba(255,255,255,0.05);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 18px;
  transition: 0.3s;
}

.social-link:hover {
  background: #7c3aed;
  transform: translateY(-4px);
}
</style>