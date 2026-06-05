<template>
  <section id="skills" class="section skills">
    <h2 class="section-title gradient-text">Technical Skills</h2>
    <p class="section-subtitle">Technologies I work with</p>
    
    <div class="skills-grid">
      <div 
        v-for="(category, index) in skillCategories" 
        :key="category.name"
        class="skill-category glass card-hover"
        v-motion-slide-bottom
        :delay="index * 100"
      >
        <div class="category-header">
          <component :is="category.icon" class="category-icon" :size="28" />
          <h3>{{ category.name }}</h3>
        </div>
        
        <div class="skills-list">
          <div 
            v-for="skill in category.skills" 
            :key="skill.name"
            class="skill-item"
          >
            <span class="skill-name">{{ skill.name }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="tech-stack" v-motion-slide-bottom>
      <h3>Tools & Platforms</h3>
      <div class="tech-tags">
        <span v-for="tech in technologies" :key="tech" class="tech-tag">
          {{ tech }}
        </span>
      </div>
    </div>
  </section>
</template>

<script setup>
import { 
  Code2, 
  Database, 
  Cloud, 
  Wrench,
} from 'lucide-vue-next'
import { markRaw } from 'vue'

const skillCategories = [
  {
    name: 'Programming',
    icon: markRaw(Code2),
    skills: [
      { name: 'Python' },
      { name: 'JavaScript' },
      { name: 'HTML/CSS' },
      { name: 'SQL' }
    ]
  },
  {
    name: 'Frameworks & Libraries',
    icon: markRaw(Database),
    skills: [
      { name: 'Django' },
      { name: 'Vue.js' },
      { name: 'NumPy/Pandas' },
      { name: 'Matplotlib' }
    ]
  },
  {
    name: 'Cloud & Data',
    icon: markRaw(Cloud),
    skills: [
      { name: 'AWS Basics' },
      { name: 'Power BI' },
      { name: 'Oracle Cloud' },
      { name: 'MySQL' }
    ]
  },
  {
    name: 'Engineering Tools',
    icon: markRaw(Wrench),
    skills: [
      { name: 'MATLAB' },
      { name: 'Arduino IDE' },
      { name: 'Keil/Multisim' },
      { name: 'Cadence' }
    ]
  }
]

const technologies = [
  'Git', 'GitHub', 'VS Code', 'Jupyter Notebook', 'Google Colab', 
  'Solid Edge', 'Streamlit', 'Hugging Face', 'Power Query', 'DAX'
]
</script>

<style scoped>
.skills-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 2rem;
  margin-bottom: 4rem;
}

.skill-category {
  padding: 2rem;
  border-radius: 20px;
}

.category-header {
  display: flex;
  align-items: center;
  gap: 12px;
  margin-bottom: 1.5rem;
}

.category-icon {
  color: var(--primary);
}

.category-header h3 {
  font-size: 1.25rem;
  color: var(--light);
}

.skills-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.skill-name {
  font-size: 0.9rem;
  color: var(--light);
}

.tech-stack {
  text-align: center;
  padding: 3rem;
  background: rgba(99, 102, 241, 0.05);
  border-radius: 20px;
  border: 1px solid rgba(99, 102, 241, 0.2);
}

.tech-stack h3 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  color: var(--light);
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 1rem;
}

.tech-tag {
  padding: 10px 20px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 50px;
  font-size: 0.9rem;
  color: var(--light);
  transition: all 0.3s ease;
}

.tech-tag:hover {
  background: var(--primary);
  transform: translateY(-2px);
}

@media (max-width: 968px) {
  .skills-grid {
    grid-template-columns: 1fr;
  }
}
</style>