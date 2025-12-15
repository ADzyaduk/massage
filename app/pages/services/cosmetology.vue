<template>
  <UContainer class="py-12 md:py-20">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-4xl md:text-5xl font-bold mb-8 text-center">
        Услуги косметологии
      </h1>

      <div class="space-y-8">
        <UCard
          v-for="service in services"
          :key="service.id"
          class="hover:shadow-lg transition-shadow"
        >
          <template #header>
            <div class="flex justify-between items-start">
              <h2 class="text-2xl font-semibold">{{ service.title }}</h2>
              <span class="text-xl font-bold text-primary">{{ service.price }}</span>
            </div>
          </template>

          <div class="space-y-4">
            <p class="text-gray-600">{{ service.description }}</p>

            <div v-if="service.duration" class="flex items-center gap-2 text-sm text-gray-500">
              <UIcon name="i-heroicons-clock" class="w-4 h-4" />
              <span>Длительность: {{ service.duration }}</span>
            </div>

            <div v-if="service.features && service.features.length" class="mt-4">
              <p class="font-semibold mb-2">Что входит в услугу:</p>
              <ul class="list-disc list-inside space-y-1 text-gray-600">
                <li v-for="feature in service.features" :key="feature">
                  {{ feature }}
                </li>
              </ul>
            </div>
          </div>
        </UCard>
      </div>
    </div>
  </UContainer>
</template>

<script setup lang="ts">
interface Service {
  id: number
  title: string
  description: string
  price: string
  duration?: string
  features?: string[]
}

const services: Service[] = [
  {
    id: 1,
    title: 'Чистка лица',
    description: 'Профессиональная чистка лица с использованием качественной косметики. Удаление черных точек, комедонов и загрязнений.',
    price: 'от 2500 ₽',
    duration: '60 минут',
    features: [
      'Глубокая чистка пор',
      'Увлажнение и питание',
      'Успокаивающая маска'
    ]
  },
  {
    id: 2,
    title: 'Комплексный уход за лицом',
    description: 'Полный комплекс процедур для ухода за кожей лица с индивидуальным подбором средств в зависимости от типа кожи.',
    price: 'от 3500 ₽',
    duration: '90 минут',
    features: [
      'Диагностика кожи',
      'Очищение и тонизирование',
      'Питание и увлажнение',
      'Массаж лица'
    ]
  },
  {
    id: 3,
    title: 'Пилинг',
    description: 'Химический или механический пилинг для обновления кожи, удаления омертвевших клеток и улучшения текстуры кожи.',
    price: 'от 2000 ₽',
    duration: '45 минут',
    features: [
      'Выбор типа пилинга',
      'Подготовка кожи',
      'Восстановительная маска'
    ]
  },
  {
    id: 4,
    title: 'Массаж лица',
    description: 'Омолаживающий массаж лица для улучшения тонуса кожи, разглаживания морщин и улучшения кровообращения.',
    price: 'от 1800 ₽',
    duration: '40 минут',
    features: [
      'Лимфодренажный массаж',
      'Работа с мимическими мышцами',
      'Использование масел'
    ]
  },
  {
    id: 5,
    title: 'Уход за телом',
    description: 'Комплексные процедуры по уходу за кожей тела: обертывания, скрабирование, увлажнение и питание.',
    price: 'от 3000 ₽',
    duration: '90 минут',
    features: [
      'Скрабирование',
      'Обертывание',
      'Увлажнение и питание'
    ]
  }
]

useHead({
  title: 'Услуги косметологии - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Профессиональные косметологические услуги для красоты и здоровья кожи' }
  ]
})
</script>
