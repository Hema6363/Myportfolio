<template>
  <section id="contact" class="section contact">
    <h2 class="section-title gradient-text">Get In Touch</h2>
    <p class="section-subtitle">Let's work together</p>
    
    <div class="contact-content">
      <div class="contact-info glass" v-motion-slide-left>
        <h3>Let's discuss your project</h3>
        <p>
          I'm currently looking for new opportunities in software development, 
          AI/ML, and electronics engineering. Whether you have a question or 
          just want to say hi, I'll try my best to get back to you!
        </p>
        
        <div class="contact-details">
          <a href="mailto:hemarangegowda2004@gmail.com" class="contact-item">
            <div class="contact-icon">
              <Mail :size="20" />
            </div>
            <div>
              <span class="label">Email</span>
              <span class="value">hemarangegowda2004@gmail.com</span>
            </div>
          </a>
          
          <a href="tel:+917899425153" class="contact-item">
            <div class="contact-icon">
              <Phone :size="20" />
            </div>
            <div>
              <span class="label">Phone</span>
              <span class="value">+91 7899425153</span>
            </div>
          </a>
          
          <div class="contact-item">
            <div class="contact-icon">
              <MapPin :size="20" />
            </div>
            <div>
              <span class="label">Location</span>
              <span class="value">Bengaluru, Karnataka</span>
            </div>
          </div>
        </div>

        <div class="social-links">
          <a 
            v-for="social in socials" 
            :key="social.name"
            :href="social.url"
            target="_blank"
            class="social-btn"
            :title="social.name"
          >
            <component :is="social.icon" :size="20" />
          </a>
        </div>
      </div>

      <form class="contact-form glass" @submit.prevent="handleSubmit" v-motion-slide-right>
        <div class="form-group">
          <label for="name">Name</label>
          <input 
            type="text" 
            id="name" 
            v-model="form.name"
            placeholder="Your name"
            required
          />
        </div>
        
        <div class="form-group">
          <label for="email">Email</label>
          <input 
            type="email" 
            id="email" 
            v-model="form.email"
            placeholder="your@email.com"
            required
          />
        </div>
        
        <div class="form-group">
          <label for="message">Message</label>
          <textarea 
            id="message" 
            v-model="form.message"
            rows="5"
            placeholder="Your message..."
            required
          ></textarea>
        </div>
        
        <button type="submit" class="btn-primary submit-btn" :disabled="sending">
          <Send v-if="!sending" :size="18" />
          <Loader2 v-else class="spin" :size="18" />
          {{ sending ? 'Sending...' : 'Send Message' }}
        </button>

        <div v-if="status" class="status-message" :class="status.type">
          {{ status.message }}
        </div>
      </form>
    </div>
  </section>
</template>

<script setup>
import { ref, markRaw } from 'vue'
import { 
  Mail, 
  Phone, 
  MapPin, 
  Send,
  Loader2,
  Github,
  Linkedin,
  Code2
} from 'lucide-vue-next'

const form = ref({
  name: '',
  email: '',
  message: ''
})

const sending = ref(false)
const status = ref(null)

const socials = [
  {
    name: 'GitHub',
    url: 'https://github.com/Hema6363',
    icon: markRaw(Github)
  },
  {
    name: 'LinkedIn',
    url: 'https://www.linkedin.com/in/hema-r-gowda-08b0142a7/',
    icon: markRaw(Linkedin)
  },
  {
    name: 'LeetCode',
    url: 'https://leetcode.com/u/HemaRgowda',
    icon: markRaw(Code2)
  }
]

const handleSubmit = async () => {
  sending.value = true
  
  // Simulate form submission
  await new Promise(resolve => setTimeout(resolve, 1500))
  
  status.value = {
    type: 'success',
    message: 'Thank you for your message! I will get back to you soon.'
  }
  
  form.value = { name: '', email: '', message: '' }
  sending.value = false
  
  setTimeout(() => {
    status.value = null
  }, 5000)
}
</script>

<style scoped>
.contact-content {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
}

.contact-info {
  padding: 3rem;
  border-radius: 24px;
  display: flex;
  flex-direction: column;
}

.contact-info h3 {
  font-size: 1.75rem;
  margin-bottom: 1rem;
  color: var(--light);
}

.contact-info > p {
  color: var(--gray);
  line-height: 1.7;
  margin-bottom: 2rem;
}

.contact-details {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  margin-bottom: 2rem;
}

.contact-item {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  background: rgba(255, 255, 255, 0.03);
  border-radius: 12px;
  text-decoration: none;
  transition: all 0.3s ease;
}

.contact-item:hover {
  background: rgba(99, 102, 241, 0.1);
  transform: translateX(5px);
}

.contact-icon {
  width: 48px;
  height: 48px;
  background: var(--gradient);
  border-radius: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  flex-shrink: 0;
}

.contact-item .label {
  display: block;
  font-size: 0.8rem;
  color: var(--gray);
  margin-bottom: 2px;
}

.contact-item .value {
  font-size: 0.95rem;
  color: var(--light);
  font-weight: 500;
}

.social-links {
  display: flex;
  gap: 1rem;
  margin-top: auto;
}

.social-btn {
  width: 48px;
  height: 48px;
  border-radius: 12px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--light);
  transition: all 0.3s ease;
}

.social-btn:hover {
  background: var(--primary);
  border-color: var(--primary);
  transform: translateY(-3px);
}

.contact-form {
  padding: 3rem;
  border-radius: 24px;
}

.form-group {
  margin-bottom: 1.5rem;
}

.form-group label {
  display: block;
  margin-bottom: 0.5rem;
  color: var(--light);
  font-size: 0.9rem;
  font-weight: 500;
}

.form-group input,
.form-group textarea {
  width: 100%;
  padding: 12px 16px;
  background: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  color: var(--light);
  font-family: inherit;
  font-size: 0.95rem;
  transition: all 0.3s ease;
}

.form-group input:focus,
.form-group textarea:focus {
  outline: none;
  border-color: var(--primary);
  background: rgba(255, 255, 255, 0.08);
}

.form-group input::placeholder,
.form-group textarea::placeholder {
  color: var(--gray);
}

.form-group textarea {
  resize: vertical;
  min-height: 120px;
}

.submit-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
}

.submit-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

.spin {
  animation: spin 1s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.status-message {
  margin-top: 1rem;
  padding: 1rem;
  border-radius: 12px;
  text-align: center;
  font-size: 0.9rem;
}

.status-message.success {
  background: rgba(34, 197, 94, 0.1);
  border: 1px solid rgba(34, 197, 94, 0.3);
  color: #22c55e;
}

@media (max-width: 968px) {
  .contact-content {
    grid-template-columns: 1fr;
  }

  .contact-info,
  .contact-form {
    padding: 2rem;
  }
}
</style>