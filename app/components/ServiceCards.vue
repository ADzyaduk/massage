<template>
  <section class="py-16 md:py-24">
    <UContainer>
      <h2 class="text-3xl md:text-4xl font-bold text-center mb-12">
        Наши услуги
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-6 md:gap-8">
        <!-- Массаж -->
        <UCard
          class="hover:shadow-lg transition-shadow cursor-pointer"
          @click="navigateTo('/services/massage')"
        >
          <template #header>
            <div class="text-center p-6">
              <UIcon name="i-heroicons-hand-raised" class="w-16 h-16 mx-auto mb-4 text-muted" />
              <h3 class="text-2xl font-semibold">Массаж</h3>
            </div>
          </template>

          <div class="p-6 pt-0">
            <p class="text-muted text-center">
              Профессиональный массаж для расслабления и восстановления
            </p>
          </div>
        </UCard>

        <!-- Косметология (выделенная) -->
        <UCard
          class="hover:shadow-xl transition-shadow cursor-pointer scale-105 shadow-lg"
          @click="navigateTo('/services/cosmetology')"
        >
          <template #header>
            <div class="text-center p-6">
              <UIcon name="i-heroicons-sparkles" class="w-20 h-20 mx-auto mb-4 text-muted" />
              <h3 class="text-2xl font-semibold">Косметология</h3>
            </div>
          </template>

          <div class="p-6 pt-0">
            <p class="text-muted text-center">
              Современные процедуры для красоты и здоровья кожи
            </p>
          </div>
        </UCard>

        <!-- Депиляция -->
        <UCard
          class="hover:shadow-lg transition-shadow cursor-pointer"
          @click="navigateTo('/services/depilation')"
        >
          <template #header>
            <div class="text-center p-6">
              <UIcon name="i-heroicons-scissors" class="w-16 h-16 mx-auto mb-4 text-muted" />
              <h3 class="text-2xl font-semibold">Депиляция</h3>
            </div>
          </template>

          <div class="p-6 pt-0">
            <p class="text-muted text-center">
              Безболезненная и эффективная депиляция
            </p>
          </div>
        </UCard>
      </div>
    </UContainer>
  </section>
</template>

<script setup lang="ts">
</script>
