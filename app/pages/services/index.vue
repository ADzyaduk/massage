<template>
  <UContainer class="py-12 md:py-20">
    <h1 class="text-4xl md:text-5xl font-bold mb-12 text-center">
      Наши услуги
    </h1>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8 mb-12">
      <UCard
        class="hover:shadow-lg transition-shadow cursor-pointer"
        @click="navigateTo('/services/massage')"
      >
        <template #header>
          <div class="text-center p-6">
            <UIcon name="i-heroicons-hand-raised" class="w-16 h-16 mx-auto mb-4 text-gray-600" />
            <h2 class="text-2xl font-semibold">Массаж</h2>
          </div>
        </template>

        <div class="p-6 pt-0 text-center">
          <p class="text-gray-600 mb-4">
            Профессиональный массаж для расслабления и восстановления
          </p>
          <UButton color="primary" variant="outline">
            Подробнее
          </UButton>
        </div>
      </UCard>

      <UCard
        class="hover:shadow-lg transition-shadow cursor-pointer"
        @click="navigateTo('/services/cosmetology')"
      >
        <template #header>
          <div class="text-center p-6">
            <UIcon name="i-heroicons-sparkles" class="w-16 h-16 mx-auto mb-4 text-gray-600" />
            <h2 class="text-2xl font-semibold">Косметология</h2>
          </div>
        </template>

        <div class="p-6 pt-0 text-center">
          <p class="text-gray-600 mb-4">
            Современные процедуры для красоты и здоровья кожи
          </p>
          <UButton color="primary" variant="outline">
            Подробнее
          </UButton>
        </div>
      </UCard>

      <UCard
        class="hover:shadow-lg transition-shadow cursor-pointer"
        @click="navigateTo('/services/depilation')"
      >
        <template #header>
          <div class="text-center p-6">
            <UIcon name="i-heroicons-scissors" class="w-16 h-16 mx-auto mb-4 text-gray-600" />
            <h2 class="text-2xl font-semibold">Депиляция</h2>
          </div>
        </template>

        <div class="p-6 pt-0 text-center">
          <p class="text-gray-600 mb-4">
            Безболезненная и эффективная депиляция
          </p>
          <UButton color="primary" variant="outline">
            Подробнее
          </UButton>
        </div>
      </UCard>
    </div>
  </UContainer>
</template>

<script setup lang="ts">
useHead({
  title: 'Услуги - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Полный список наших услуг: массаж, косметология, депиляция' }
  ]
})
</script>
