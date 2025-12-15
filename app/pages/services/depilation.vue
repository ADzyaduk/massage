<template>
  <UContainer class="py-12 md:py-20">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-4xl md:text-5xl font-bold mb-8 text-center">
        Услуги депиляции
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

            <div v-if="service.areas && service.areas.length" class="mt-4">
              <p class="font-semibold mb-2">Области депиляции:</p>
              <ul class="list-disc list-inside space-y-1 text-gray-600">
                <li v-for="area in service.areas" :key="area">
                  {{ area }}
                </li>
              </ul>
            </div>

            <div v-if="service.features && service.features.length" class="mt-4">
              <p class="font-semibold mb-2">Преимущества:</p>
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
  areas?: string[]
  features?: string[]
}

const services: Service[] = [
  {
    id: 1,
    title: 'Шугаринг',
    description: 'Безболезненная депиляция сахарной пастой для гладкости кожи. Натуральный состав и длительный эффект.',
    price: 'от 1500 ₽',
    duration: '30-60 минут',
    areas: [
      'Ноги полностью',
      'Бикини',
      'Подмышки',
      'Руки',
      'Лицо'
    ],
    features: [
      'Натуральный состав',
      'Меньше болезненных ощущений',
      'Длительный эффект',
      'Подходит для чувствительной кожи'
    ]
  },
  {
    id: 2,
    title: 'Восковая депиляция',
    description: 'Быстрая и эффективная депиляция горячим воском. Профессиональные материалы и техники.',
    price: 'от 1800 ₽',
    duration: '30-60 минут',
    areas: [
      'Ноги полностью',
      'Бикини',
      'Подмышки',
      'Руки',
      'Лицо'
    ],
    features: [
      'Быстрое выполнение',
      'Эффективное удаление волос',
      'Длительный результат',
      'Профессиональные материалы'
    ]
  },
  {
    id: 3,
    title: 'Лазерная депиляция',
    description: 'Современный метод удаления волос с помощью лазера. Длительный эффект и возможность полного удаления волос.',
    price: 'от 3000 ₽',
    duration: '20-40 минут',
    areas: [
      'Ноги полностью',
      'Бикини',
      'Подмышки',
      'Руки',
      'Лицо',
      'Спина',
      'Грудь'
    ],
    features: [
      'Длительный эффект',
      'Возможность полного удаления',
      'Безболезненно',
      'Быстрое выполнение'
    ]
  },
  {
    id: 4,
    title: 'Электроэпиляция',
    description: 'Постоянное удаление волос с помощью электрического тока. Идеально для небольших областей.',
    price: 'от 2500 ₽',
    duration: '30-60 минут',
    areas: [
      'Брови',
      'Верхняя губа',
      'Подбородок',
      'Бикини (коррекция)'
    ],
    features: [
      'Постоянное удаление',
      'Точность',
      'Подходит для любых типов волос',
      'Индивидуальный подход'
    ]
  }
]

useHead({
  title: 'Услуги депиляции - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Профессиональные услуги депиляции различных видов' }
  ]
})
</script>
