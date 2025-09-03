<template>
  <div class="feature-card" :class="{ 'feature-card--highlighted': isHighlighted }">
    <div class="feature-card__icon">{{ icon }}</div>
    <div class="feature-card__content">
      <h3 class="feature-card__title">{{ title }}</h3>
      <p class="feature-card__description">{{ description }}</p>
    </div>
    <button 
      class="feature-card__button" 
      @click="toggleHighlight"
      :class="{ 'feature-card__button--active': isHighlighted }"
    >
      {{ isHighlighted ? 'Unhighlight' : 'Highlight' }}
    </button>
    <AsyncTest />
  </div>
</template>

<script setup>
import { defineAsyncComponent, ref } from 'vue';


const AsyncTest = defineAsyncComponent(() => import('./Test.vue'));

const props = defineProps({
  icon: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  description: {
    type: String,
    required: true
  }
});

const isHighlighted = ref(false);

const toggleHighlight = () => {
  isHighlighted.value = !isHighlighted.value;
};
</script>

<style lang="scss" scoped>
.feature-card {
  background: var(--background-color);
  border: 2px solid var(--border-color);
  border-radius: 12px;
  padding: 1.5rem;
  margin: 1rem 0;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  
  &:hover {
    transform: translateY(-2px);
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
  }
  
  &--highlighted {
    border-color: var(--primary-color);
    background: linear-gradient(135deg, var(--accent-color) 0%, var(--background-color) 100%);
    
    &::before {
      content: '';
      position: absolute;
      top: 0;
      left: 0;
      right: 0;
      height: 4px;
      background: linear-gradient(90deg, var(--primary-color), var(--primary-hover));
    }
  }
  
  &__icon {
    font-size: 2.5rem;
    margin-bottom: 1rem;
    text-align: center;
  }
  
  &__content {
    margin-bottom: 1.5rem;
  }
  
  &__title {
    color: var(--text-color);
    margin: 0 0 0.5rem 0;
    font-size: 1.25rem;
    font-weight: 600;
  }
  
  &__description {
    color: var(--text-color);
    opacity: 0.8;
    margin: 0;
    line-height: 1.5;
  }
  
  &__button {
    background: var(--primary-color);
    color: white;
    border: none;
    padding: 0.75rem 1.5rem;
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.9rem;
    font-weight: 500;
    transition: all 0.2s ease;
    width: 100%;
    
    &:hover {
      background: var(--primary-hover);
      transform: translateY(-1px);
    }
    
    &:active {
      transform: translateY(0);
    }
    
    &--active {
      color: var(--background-color);
      background: var(--text-color);
      
      &:hover {
        background: var(--text-color);
        opacity: 0.9;
      }
    }
  }
}

// Responsive design
@media (max-width: 768px) {
  .feature-card {
    padding: 1rem;
    margin: 0.5rem 0;
    
    &__icon {
      font-size: 2rem;
    }
    
    &__title {
      font-size: 1.1rem;
    }
    
    &__button {
      padding: 0.6rem 1.2rem;
      font-size: 0.85rem;
    }
  }
}
</style>
