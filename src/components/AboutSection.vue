<template>
  <section id="about" class="section about">
    <h2 class="section-title gradient-text">About Me</h2>
    <p class="section-subtitle">Get to know me better</p>
    
    <div class="about-content">
      <div class="about-card glass" v-motion-slide-bottom>
        <div class="about-grid">
          <div class="about-info">
            <h3>Who am I?</h3>
            <p>
              I'm a motivated and results-driven aspiring Electronics and Communication Engineer 
              currently pursuing my B.E. at CMR Institute of Technology, Bengaluru. With a strong 
              academic foundation (CGPA: 8.2), I blend technical expertise with creative 
              problem-solving.
            </p>
            <p>
              My journey spans across AI/ML, full-stack web development, and data visualization. 
              I've filed a patent for CareConnect, a medical device for medication management, 
              and actively participate in hackathons and technical competitions.
            </p>
            
            <div class="quick-facts">
              <div class="fact">
                <MapPin :size="18" />
                <span>Bengaluru, Karnataka</span>
              </div>
              <div class="fact">
                <GraduationCap :size="18" />
                <span>CMR Institute of Technology</span>
              </div>
              <div class="fact">
                <Calendar :size="18" />
                <span>Graduation: 2026</span>
              </div>
            </div>
          </div>
          
          <div class="languages-card">
            <h3>Languages</h3>
            <div class="language-list">
              <div v-for="lang in languages" :key="lang.name" class="language-item">
                <span class="lang-name">{{ lang.name }}</span>
                <div class="lang-level">
                  <div class="lang-bar" :style="{ width: lang.level + '%' }"></div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <div class="achievements-grid">
        <div 
          v-for="(achievement, index) in achievements" 
          :key="index"
          class="achievement-card glass card-hover"
          v-motion-slide-bottom
          :delay="index * 100"
        >
          <component :is="achievement.icon" class="achievement-icon" :size="32" />
          <h4>{{ achievement.title }}</h4>
          <p>{{ achievement.description }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { MapPin, GraduationCap, Calendar, Trophy, FileText, Users, Music } from 'lucide-vue-next'
import { markRaw } from 'vue'

const languages = [
  { name: 'Kannada', level: 100 },
  { name: 'English', level: 95 },
  { name: 'Hindi', level: 85 },
  { name: 'Tamil', level: 70 },
  { name: 'Telugu', level: 60 }
]

const achievements = [
  {
    icon: markRaw(Trophy),
    title: '2nd Place',
    description: 'State Level Intercollege Kabaddi Tournament (SPARDHA-2024)'
  },
  {
    icon: markRaw(FileText),
    title: 'Patent Filed',
    description: 'CareConnect - Medical device for medication management'
  },
  {
    icon: markRaw(Users),
    title: 'Leadership',
    description: 'Student Placement Coordinator & Class Representative'
  },
  {
    icon: markRaw(Music),
    title: 'Cultural',
    description: 'Active member of Music Club & Kannada Sangha'
  }
]
</script>

<style scoped>
.about-content {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.about-card {
  padding: 3rem;
  border-radius: 24px;
}

.about-grid {
  display: grid;
  grid-template-columns: 2fr 1fr;
  gap: 3rem;
}

.about-info h3 {
  font-size: 1.5rem;
  margin-bottom: 1rem;
  color: var(--light);
}

.about-info p {
  color: var(--gray);
  line-height: 1.7;
  margin-bottom: 1rem;
}

.quick-facts {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  margin-top: 1.5rem;
}

.fact {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: rgba(99, 102, 241, 0.1);
  border-radius: 50px;
  font-size: 0.875rem;
  color: var(--primary);
}

.languages-card h3 {
  font-size: 1.25rem;
  margin-bottom: 1.5rem;
  color: var(--light);
}

.language-list {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.language-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.lang-name {
  font-size: 0.875rem;
  color: var(--gray);
}

.lang-level {
  height: 6px;
  background: rgba(255, 255, 255, 0.1);
  border-radius: 3px;
  overflow: hidden;
}

.lang-bar {
  height: 100%;
  background: var(--gradient);
  border-radius: 3px;
  transition: width 1s ease;
}

.achievements-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1.5rem;
}

.achievement-card {
  padding: 2rem;
  border-radius: 16px;
  text-align: center;
}

.achievement-icon {
  color: var(--primary);
  margin-bottom: 1rem;
}

.achievement-card h4 {
  font-size: 1.125rem;
  margin-bottom: 0.5rem;
  color: var(--light);
}

.achievement-card p {
  font-size: 0.875rem;
  color: var(--gray);
  line-height: 1.5;
}

@media (max-width: 968px) {
  .about-grid {
    grid-template-columns: 1fr;
  }

  .achievements-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 568px) {
  .about-card {
    padding: 1.5rem;
  }

  .achievements-grid {
    grid-template-columns: 1fr;
  }
}
</style>