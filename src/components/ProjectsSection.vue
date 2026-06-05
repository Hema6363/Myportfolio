<template>
  <section id="projects" class="section projects">
    <h2 class="section-title gradient-text">Featured Projects</h2>
    <p class="section-subtitle">Some of my best work</p>
    
    <div class="projects-grid">
      <div 
        v-for="(project, index) in projects" 
        :key="project.title"
        class="project-card glass card-hover"
        v-motion-slide-bottom
        :delay="index * 150"
        @mouseenter="activeProject = index"
        @mouseleave="activeProject = null"
      >
        <div class="project-image">
          <div class="project-icon" :style="{ background: project.gradient }">
            <component :is="project.icon" :size="48" color="white" />
          </div>
          <div class="project-overlay" :class="{ 'active': activeProject === index }">
            <a v-if="project.link" :href="project.link" target="_blank" class="view-btn">
              <ExternalLink :size="20" />
              View Project
            </a>
          </div>
        </div>
        
        <div class="project-content">
          <h3>{{ project.title }}</h3>
          <p>{{ project.description }}</p>
          
          <div class="tech-stack-mini">
            <span v-for="tech in project.tech" :key="tech" class="tech-pill">
              {{ tech }}
            </span>
          </div>
          
          <div class="project-features">
            <h4>Key Features:</h4>
            <ul>
              <li v-for="feature in project.features" :key="feature">
                <Check :size="14" />
                {{ feature }}
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ref, markRaw } from 'vue'
import { 
  Wallet, 
  ShoppingCart, 
  BarChart3, 
  ExternalLink,
  Check
} from 'lucide-vue-next'

const activeProject = ref(null)

const projects = [
  {
    title: 'AI-Powered Personal Finance Assistant',
    description: 'An intelligent financial assistant that analyzes expense data to identify spending patterns and provide personalized budget insights using NLP.',
    icon: markRaw(Wallet),
    gradient: 'linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%)',
    tech: ['Python', 'Pandas', 'Hugging Face', 'Streamlit', 'Matplotlib'],
    features: [
      'Automated expense categorization',
      'Natural language summaries',
      'Interactive financial dashboard',
      'Trend analysis & visualization'
    ],
    link:'https://github.com/Hema6363/AI-powered-finance-assistant'
  },
  {
    title: 'Mini E-Commerce Store',
    description: 'Full-stack e-commerce web application with real-time currency conversion, user authentication, and admin controls.',
    icon: markRaw(ShoppingCart),
    gradient: 'linear-gradient(135deg, #ec4899 0%, #f43f5e 100%)',
    tech: ['Django', 'Python', 'JavaScript', 'SQLite', 'ExchangeRate API'],
    features: [
      'Real-time currency conversion',
      'AJAX dynamic price updates',
      'User authentication system',
      'Admin product management'
    ],
    link: "https://github.com/Hema6363/Mini-E-Commerce-Website"
  },
  {
    title: 'Power BI Sales Dashboard',
    description: 'Interactive business intelligence dashboard for visualizing sales trends and deriving actionable insights.',
    icon: markRaw(BarChart3),
    gradient: 'linear-gradient(135deg, #f59e0b 0%, #ef4444 100%)',
    tech: ['Power BI', 'DAX', 'Power Query', 'Excel/CSV'],
    features: [
      'Dynamic KPIs & metrics',
      'Regional performance tracking',
      'Product performance analysis',
      'Data modeling with Power Query'
    ],
    link: null
  }
]
</script>

<style scoped>
.projects-grid {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

.project-card {
  display: grid;
  grid-template-columns: 300px 1fr;
  border-radius: 24px;
  overflow: hidden;
  min-height: 350px;
}

.project-image {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(255, 255, 255, 0.03);
}

.project-icon {
  width: 120px;
  height: 120px;
  border-radius: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
}

.project-overlay {
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.8);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.project-overlay.active {
  opacity: 1;
}

.view-btn {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 24px;
  background: white;
  color: var(--dark);
  border-radius: 50px;
  text-decoration: none;
  font-weight: 600;
  transform: translateY(20px);
  transition: transform 0.3s ease;
}

.project-overlay.active .view-btn {
  transform: translateY(0);
}

.project-content {
  padding: 2.5rem;
  display: flex;
  flex-direction: column;
}

.project-content h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--light);
}

.project-content > p {
  color: var(--gray);
  line-height: 1.6;
  margin-bottom: 1.5rem;
}

.tech-stack-mini {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

.tech-pill {
  padding: 6px 14px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 50px;
  font-size: 0.8rem;
  color: var(--primary);
}

.project-features h4 {
  font-size: 0.9rem;
  color: var(--light);
  margin-bottom: 0.75rem;
}

.project-features ul {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 0.5rem;
}

.project-features li {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 0.875rem;
  color: var(--gray);
}

.project-features li svg {
  color: var(--primary);
  flex-shrink: 0;
}

@media (max-width: 768px) {
  .project-card {
    grid-template-columns: 1fr;
  }

  .project-image {
    padding: 2rem;
    min-height: 200px;
  }

  .project-features ul {
    grid-template-columns: 1fr;
  }
}
</style>