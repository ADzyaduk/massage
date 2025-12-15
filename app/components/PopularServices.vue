<template>
  <section class="py-16 md:py-24 ">
    <UContainer>
      <h2 class="text-3xl md:text-4xl font-bold text-center mb-12">
        Популярные услуги
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
        <UCard v-for="service in popularServices" :key="service.id" class="hover:shadow-lg transition-shadow">
          <template #header>
            <h3 class="text-xl font-semibold p-4 pb-2">
              {{ service.title }}
            </h3>
          </template>

          <div class="p-4 pt-0">
            <p class="text-muted mb-4">
              {{ service.description }}
            </p>
            <p class="text-lg font-semibold text-primary">
              {{ service.price }}
            </p>
          </div>
        </UCard>
      </div>
    </UContainer>
  </section>
</template>

<script setup lang="ts">
interface PopularService {
  id: number
  title: string
  description: string
  price: string
}

const popularServices: PopularService[] = [
  {
    id: 1,
    title: 'Классический массаж',
    description: 'Расслабляющий массаж всего тела для снятия напряжения и стресса',
    price: 'от 2000 ₽'
  },
  {
    id: 2,
    title: 'Чистка лица',
    description: 'Профессиональная чистка лица с использованием качественной косметики',
    price: 'от 2500 ₽'
  },
  {
    id: 3,
    title: 'Шугаринг',
    description: 'Безболезненная депиляция сахарной пастой для гладкости кожи',
    price: 'от 1500 ₽'
  },
  {
    id: 4,
    title: 'Антицеллюлитный массаж',
    description: 'Специальный массаж для коррекции фигуры и борьбы с целлюлитом',
    price: 'от 3000 ₽'
  },
  {
    id: 5,
    title: 'Уход за лицом',
    description: 'Комплексный уход за кожей лица с индивидуальным подбором средств',
    price: 'от 3500 ₽'
  },
  {
    id: 6,
    title: 'Восковая депиляция',
    description: 'Быстрая и эффективная депиляция горячим воском',
    price: 'от 1800 ₽'
  }
]
</script>
