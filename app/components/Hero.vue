<template>
  <section class="py-20 md:py-32">
    <UContainer>
      <div class="text-center max-w-3xl mx-auto">
        <h1 class="text-4xl md:text-5xl lg:text-6xl font-bold mb-6">
          Добро пожаловать в наш кабинет
        </h1>
        <p class="text-lg md:text-xl text-muted mb-8">
          Профессиональные услуги массажа, косметологии и депиляции.
          Забота о вашем здоровье и красоте.
        </p>
        <UButton
          size="xl"
          color="primary"
          @click="handleCall"
        >
          <UIcon name="i-heroicons-phone" class="w-5 h-5 mr-2" />
          Записаться на прием
        </UButton>
      </div>
    </UContainer>
  </section>
</template>

<script setup lang="ts">
const handleCall = () => {
  // Заглушка для звонка - можно заменить на реальный номер
  window.location.href = 'tel:+7XXXXXXXXXX'
}
</script>
