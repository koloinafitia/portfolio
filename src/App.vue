<script>
import Aos from 'aos'
import 'aos/dist/aos.css'
import Navbar from './components/Navbar.vue'
import Hero from './components/Hero.vue'
import Services from './components/Services.vue'
import About from './components/About.vue'
import Projects from './components/Projects.vue'
import Footer from './components/Footer.vue'
import Skills from './components/Skills.vue'
import Contact from './components/Contact.vue'

export default {
  components: {
    Navbar,
    Hero,
    Services,
    About,
    Projects,
    Skills,
    Contact,
    Footer,
   
  }
}
</script>

<template>
  <Navbar/>
   <Hero/>
   <Services/>
   <About/>   
   <Skills/>
   <Projects/>
   <Contact/>
   <Footer/>
</template>
