<template>
  <section id="experience" class="section experience">
    <h2 class="section-title gradient-text">Experience & Activities</h2>
    <p class="section-subtitle">My journey and achievements</p>
    
    <div class="timeline">
      <div 
        v-for="(item, index) in experiences" 
        :key="index"
        class="timeline-item"
        v-motion-slide-bottom
        :delay="index * 150"
      >
        <div class="timeline-marker" :class="item.type">
          <component :is="item.icon" :size="20" />
        </div>
        
        <div class="timeline-content glass">
          <div class="timeline-header">
            <div>
              <h3>{{ item.title }}</h3>
              <span class="timeline-org">{{ item.organization }}</span>
            </div>
            <span class="timeline-date">{{ item.date }}</span>
          </div>
          <p>{{ item.description }}</p>
          <div v-if="item.tags" class="timeline-tags">
            <span v-for="tag in item.tags" :key="tag" class="tag">{{ tag }}</span>
          </div>
        </div>
      </div>
    </div>

    <div class="certifications">
      <h3>Certifications</h3>
      <div class="cert-grid">
        <div 
          v-for="(cert, index) in certifications" 
          :key="index"
          class="cert-card glass card-hover"
          v-motion-slide-bottom
          :delay="index * 100"
        >
          <Award class="cert-icon" :size="32" />
          <h4>{{ cert.name }}</h4>
          <p>{{ cert.issuer }}</p>
          <span class="cert-year">{{ cert.year }}</span>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
import { markRaw } from 'vue'
import { 
  Briefcase, 
  Trophy, 
  FileText, 
  Users, 
  Code2,
  Award,
  Mic
} from 'lucide-vue-next'

const experiences = [
  {
    type: 'leadership',
    icon: markRaw(Users),
    title: 'Student Placement Coordinator',
    organization: 'CMR Institute of Technology',
    date: '2024 - Present',
    description: 'Coordinating placement drives, managing student databases, and facilitating communication between students and recruiters.',
    tags: ['Leadership', 'Management', 'Communication']
  },
  {
    type: 'technical',
    icon: markRaw(Code2),
    title: 'Hackathon Participant',
    organization: 'Nokia & Adobe',
    date: '2025',
    description: 'Selected for 2nd round of Nokia Student Hackathon 2025. Participated in Adobe Hackathon 2025.',
    tags: ['Problem Solving', 'Teamwork', 'Innovation']
  },
  {
    type: 'achievement',
    icon: markRaw(Trophy),
    title: 'State Level Kabaddi',
    organization: 'SPARDHA-2024, CMRIT',
    date: '2024',
    description: 'Secured 2nd place in State Level Intercollege Kabaddi tournament.',
    tags: ['Sports', 'Teamwork', 'Discipline']
  },
  {
    type: 'research',
    icon: markRaw(FileText),
    title: 'Patent Filed',
    organization: 'CareConnect',
    date: '2024',
    description: 'Filed patent for a medical device that helps patients with proper medicine intake timing.',
    tags: ['Innovation', 'Healthcare', 'IoT']
  },
  {
    type: 'research',
    icon: markRaw(Mic),
    title: 'Paper Presentation',
    organization: 'Technical Seminar',
    date: '2024',
    description: 'Presented research on "State of Art IoT and Edge Embedded Systems for Real-Time Machine Vision Applications".',
    tags: ['Research', 'IoT', 'Embedded Systems']
  },
  {
    type: 'cultural',
    icon: markRaw(Briefcase),
    title: 'Cultural Activities',
    organization: 'CMRIT Music Club & Kannada Sangha',
    date: '2022 - Present',
    description: 'Member of Arohan (Music Club) and Samskruthi Kannada Sangha. Performed at TEDx events and organized Aisiri-2024.',
    tags: ['Music', 'Event Management', 'Culture']
  }
]

const certifications = [
  {
    name: 'SQL Using AI Workshop',
    issuer: 'AI4Techies',
    year: '2024'
  },
  {
    name: 'Oracle Cloud Infrastructure AI Foundations',
    issuer: 'Oracle University',
    year: '2025'
  }
]
</script>

<style scoped>
.timeline {
  position: relative;
  padding-left: 40px;
  margin-bottom: 4rem;
}

.timeline::before {
  content: '';
  position: absolute;
  left: 15px;
  top: 0;
  bottom: 0;
  width: 2px;
  background: linear-gradient(to bottom, var(--primary), var(--secondary));
}

.timeline-item {
  position: relative;
  margin-bottom: 2rem;
}

.timeline-marker {
  position: absolute;
  left: -40px;
  width: 32px;
  height: 32px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  border: 3px solid var(--darker);
}

.timeline-marker.leadership { background: var(--primary); }
.timeline-marker.technical { background: var(--secondary); }
.timeline-marker.achievement { background: #f59e0b; }
.timeline-marker.research { background: #10b981; }
.timeline-marker.cultural { background: #8b5cf6; }

.timeline-content {
  padding: 1.5rem 2rem;
  border-radius: 16px;
  margin-left: 1rem;
}

.timeline-header {
  display: flex;
  justify-content: space-between;
  align-items: start;
  margin-bottom: 0.75rem;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.timeline-header h3 {
  font-size: 1.125rem;
  color: var(--light);
  margin-bottom: 0.25rem;
}

.timeline-org {
  font-size: 0.9rem;
  color: var(--primary);
  font-weight: 500;
}

.timeline-date {
  font-size: 0.875rem;
  color: var(--gray);
  padding: 4px 12px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 50px;
}

.timeline-content > p {
  color: var(--gray);
  font-size: 0.9rem;
  line-height: 1.6;
  margin-bottom: 1rem;
}

.timeline-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
}

.tag {
  padding: 4px 10px;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 4px;
  font-size: 0.75rem;
  color: var(--primary);
}

.certifications h3 {
  font-size: 1.5rem;
  margin-bottom: 1.5rem;
  text-align: center;
  color: var(--light);
}

.cert-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.cert-card {
  padding: 2rem;
  border-radius: 16px;
  text-align: center;
  position: relative;
  overflow: hidden;
}

.cert-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background: var(--gradient);
}

.cert-icon {
  color: var(--primary);
  margin-bottom: 1rem;
}

.cert-card h4 {
  font-size: 1.1rem;
  color: var(--light);
  margin-bottom: 0.5rem;
}

.cert-card p {
  font-size: 0.9rem;
  color: var(--gray);
  margin-bottom: 0.5rem;
}

.cert-year {
  display: inline-block;
  padding: 4px 12px;
  background: rgba(99, 102, 241, 0.1);
  border-radius: 50px;
  font-size: 0.8rem;
  color: var(--primary);
}

@media (max-width: 768px) {
  .timeline {
    padding-left: 30px;
  }

  .timeline-marker {
    left: -30px;
    width: 24px;
    height: 24px;
  }

  .timeline-marker svg {
    width: 14px;
    height: 14px;
  }

  .cert-grid {
    grid-template-columns: 1fr;
  }
}
</style>