<template>
  <UContainer class="py-12 md:py-20">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-4xl md:text-5xl font-bold mb-8 text-center">
        О нас
      </h1>

      <div class="prose prose-lg max-w-none space-y-6">
        <p class="text-lg text-gray-600">
          Добро пожаловать в наш кабинет! Мы рады предложить вам профессиональные услуги
          в области массажа, косметологии и депиляции.
        </p>

        <p class="text-lg text-gray-600">
          Наша команда состоит из опытных специалистов, которые постоянно совершенствуют
          свои навыки и следят за последними тенденциями в индустрии красоты и здоровья.
        </p>

        <h2 class="text-2xl font-semibold mt-8 mb-4">
          Наши преимущества
        </h2>

        <ul class="list-disc list-inside space-y-2 text-gray-600">
          <li>Профессиональные мастера с большим опытом работы</li>
          <li>Использование качественных материалов и косметики</li>
          <li>Индивидуальный подход к каждому клиенту</li>
          <li>Уютная и комфортная атмосфера</li>
          <li>Доступные цены на все виды услуг</li>
        </ul>

        <p class="text-lg text-gray-600 mt-8">
          Мы стремимся создать для вас максимально комфортные условия и помочь
          вам выглядеть и чувствовать себя лучше.
        </p>
      </div>
    </div>
  </UContainer>
</template>

<script setup lang="ts">
useHead({
  title: 'О нас - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Узнайте больше о нашем кабинете массажа, косметологии и депиляции' }
  ]
})
</script>


