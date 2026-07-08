<template>
  <section class="projects" id="proyectos" ref="sectionRef">
    <div class="container">
      <span class="projects__glow" aria-hidden="true"></span>
      <p class="eyebrow">Proyectos</p>
      <h2 class="heading">
        Trabajo <span class="gradient-text">reciente</span>
      </h2>

      <div class="projects__grid">
        <a
          v-for="project in projects"
          :key="project.name"
          :href="project.url"
          target="_blank"
          rel="noopener noreferrer"
          class="project-card"
        >
          <img
            class="project-card__media"
            :src="project.image"
            :alt="`Captura de ${project.name}`"
            loading="lazy"
          />
          <div class="project-card__body">
            <p class="project-card__title">{{ project.name }}</p>
            <p class="project-card__desc">{{ project.description }}</p>
            <ul class="project-card__tags">
              <li v-for="tag in project.tags" :key="tag">{{ tag }}</li>
            </ul>
            <span class="project-card__link">{{ project.linkText || 'Ver en GitHub →' }}</span>
          </div>
        </a>

        <div class="project-card project-card--soon">
          <p class="project-card__title">Más proyectos</p>
          <p class="project-card__desc">Próximamente. Estoy preparando más trabajo para mostrar aquí.</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const sectionRef = ref(null)

const projects = [
  {
    name: 'Portfolio',
    description: 'Este sitio: portfolio personal construido con Nuxt, animaciones con GSAP y diseño propio en SCSS.',
    tags: ['Nuxt', 'Vue.js', 'GSAP', 'SCSS'],
    url: 'https://github.com/yacoanix/portfolio',
    image: '/projects/portfolio.jpg'
  },
  {
    name: 'YacoHub',
    description: 'Hub personal con varios módulos (finanzas, productividad, automatizaciones). Esta demo pública muestra solo el de Finanzas: dashboard, transacciones, presupuestos y reportes.',
    tags: ['Laravel', 'Vue.js', 'Vuetify', 'PWA'],
    url: 'https://app.yacoanix.com/login?demo=1',
    linkText: 'Probar demo →',
    image: '/projects/yacohub.jpg'
  }
]

onMounted(() => {
  const { $gsap } = useNuxtApp()

  $gsap.from(sectionRef.value.querySelectorAll('.eyebrow, .heading, .project-card'), {
    opacity: 0,
    y: 24,
    duration: 0.7,
    ease: 'power3.out',
    stagger: 0.1,
    scrollTrigger: {
      trigger: sectionRef.value,
      start: 'top 75%'
    }
  })
})
</script>

<style lang="scss" scoped>
@use '../assets/scss/variables' as *;

.projects {
  position: relative;
  z-index: 0;
}

.container {
  position: relative;
}

.projects__glow {
  position: absolute;
  top: 0;
  right: 10%;
  width: min(50vw, 600px);
  height: min(50vw, 600px);
  background: radial-gradient(circle, rgba(139, 92, 246, 0.28), rgba(59, 130, 246, 0.14) 45%, transparent 70%);
  filter: blur(60px);
  z-index: -1;
  pointer-events: none;
}

.projects__grid {
  margin-top: 2.5rem;
  display: grid;
  gap: 1.5rem;

  @media (min-width: 700px) {
    grid-template-columns: repeat(2, 1fr);
  }
}

.project-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  border-radius: 1rem;
  border: 1px solid $border;
  background: $bg-soft;
  text-decoration: none;
  overflow: hidden;
  transition: border-color 0.25s $ease, transform 0.25s $ease;

  &:hover {
    border-color: $border-strong;
    transform: translateY(-4px);
  }
}

.project-card__media {
  width: 100%;
  aspect-ratio: 16 / 10;
  object-fit: cover;
  border-bottom: 1px solid $border;
}

.project-card__body {
  display: flex;
  flex-direction: column;
  flex: 1;
  gap: 0.75rem;
  padding: 1.75rem 2rem 2rem;
}

.project-card--soon {
  grid-column: 1 / -1;
  flex-direction: row;
  justify-content: center;
  align-items: baseline;
  gap: 0.75rem;
  border-style: dashed;
  text-align: center;
  padding: 1.25rem 2rem;

  &:hover {
    transform: none;
  }

  .project-card__title {
    color: $text-dim;
  }
}

.project-card__title {
  font-family: $font-mono;
  font-size: 1.05rem;
  color: $text;
}

.project-card__desc {
  color: $text-dim;
  line-height: 1.6;
}

.project-card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 0.25rem;

  li {
    font-family: $font-mono;
    font-size: 0.75rem;
    letter-spacing: 0.04em;
    color: $violet;
    padding: 0.25rem 0.6rem;
    border-radius: 999px;
    border: 1px solid $border;
  }
}

.project-card__link {
  margin-top: auto;
  font-family: $font-mono;
  font-size: 0.85rem;
  color: $text;

  .project-card:hover & {
    color: $violet;
  }
}
</style>
