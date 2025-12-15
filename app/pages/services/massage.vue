<template>
  <UContainer class="py-12 md:py-20">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-4xl md:text-5xl font-bold mb-8 text-center">
        Услуги массажа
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
    title: 'Классический массаж',
    description: 'Расслабляющий массаж всего тела для снятия напряжения и стресса. Помогает улучшить кровообращение и общее самочувствие.',
    price: 'от 2000 ₽',
    duration: '60 минут',
    features: [
      'Массаж всего тела',
      'Использование профессиональных масел',
      'Расслабляющая атмосфера'
    ]
  },
  {
    id: 2,
    title: 'Лечебный массаж',
    description: 'Специализированный массаж для лечения и профилактики различных заболеваний опорно-двигательного аппарата.',
    price: 'от 2500 ₽',
    duration: '60-90 минут',
    features: [
      'Индивидуальный подход',
      'Работа с проблемными зонами',
      'Консультация специалиста'
    ]
  },
  {
    id: 3,
    title: 'Антицеллюлитный массаж',
    description: 'Специальный массаж для коррекции фигуры и борьбы с целлюлитом. Улучшает тонус кожи и способствует похудению.',
    price: 'от 3000 ₽',
    duration: '60 минут',
    features: [
      'Массаж проблемных зон',
      'Использование специальных техник',
      'Курсовая программа'
    ]
  },
  {
    id: 4,
    title: 'Спортивный массаж',
    description: 'Массаж для спортсменов до и после тренировок. Помогает подготовить мышцы к нагрузкам и ускорить восстановление.',
    price: 'от 2800 ₽',
    duration: '60 минут',
    features: [
      'Разогрев мышц',
      'Восстановление после нагрузок',
      'Профилактика травм'
    ]
  },
  {
    id: 5,
    title: 'Расслабляющий массаж',
    description: 'Мягкий и нежный массаж для полного расслабления и снятия стресса. Идеально подходит для отдыха и восстановления сил.',
    price: 'от 2200 ₽',
    duration: '60 минут',
    features: [
      'Мягкие техники',
      'Ароматерапия',
      'Релаксация'
    ]
  }
]

useHead({
  title: 'Услуги массажа - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Профессиональные услуги массажа различных видов' }
  ]
})
</script>
