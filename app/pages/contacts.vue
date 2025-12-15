<template>
  <UContainer class="py-12 md:py-20">
    <div class="max-w-4xl mx-auto">
      <h1 class="text-4xl md:text-5xl font-bold mb-12 text-center">
        Контакты
      </h1>

      <div class="grid grid-cols-1 md:grid-cols-2 gap-8 mb-12">
        <!-- Контактная информация -->
        <UCard>
          <template #header>
            <h2 class="text-2xl font-semibold">Свяжитесь с нами</h2>
          </template>

          <div class="space-y-6">
            <div class="flex items-start gap-4">
              <UIcon name="i-heroicons-phone" class="w-6 h-6 mt-1 text-gray-600" />
              <div>
                <p class="font-semibold">Телефон</p>
                <a href="tel:+7XXXXXXXXXX" class="text-primary hover:underline">
                  +7 (XXX) XXX-XX-XX
                </a>
              </div>
            </div>

            <div class="flex items-start gap-4">
              <UIcon name="i-heroicons-map-pin" class="w-6 h-6 mt-1 text-gray-600" />
              <div>
                <p class="font-semibold">Адрес</p>
                <p class="text-gray-600">
                  Адрес будет указан здесь
                </p>
              </div>
            </div>

            <div class="flex items-start gap-4">
              <UIcon name="i-heroicons-clock" class="w-6 h-6 mt-1 text-gray-600" />
              <div>
                <p class="font-semibold">Режим работы</p>
                <p class="text-gray-600">
                  Пн-Пт: 9:00 - 20:00<br>
                  Сб-Вс: 10:00 - 18:00
                </p>
              </div>
            </div>
          </div>
        </UCard>

        <!-- Социальные сети -->
        <UCard>
          <template #header>
            <h2 class="text-2xl font-semibold">Мы в соцсетях</h2>
          </template>

          <div class="space-y-4">
            <a
              href="#"
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-4 p-4 rounded-lg hover:bg-gray-50 transition-colors"
            >
              <UIcon name="i-simple-icons-telegram" class="w-8 h-8 text-blue-500" />
              <div>
                <p class="font-semibold">Telegram</p>
                <p class="text-sm text-gray-600">Напишите нам в Telegram</p>
              </div>
            </a>

            <a
              href="#"
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-4 p-4 rounded-lg hover:bg-gray-50 transition-colors"
            >
              <UIcon name="i-simple-icons-whatsapp" class="w-8 h-8 text-green-500" />
              <div>
                <p class="font-semibold">WhatsApp</p>
                <p class="text-sm text-gray-600">Напишите нам в WhatsApp</p>
              </div>
            </a>

            <a
              href="#"
              target="_blank"
              rel="noopener noreferrer"
              class="flex items-center gap-4 p-4 rounded-lg hover:bg-gray-50 transition-colors"
            >
              <UIcon name="i-simple-icons-instagram" class="w-8 h-8 text-pink-500" />
              <div>
                <p class="font-semibold">Instagram</p>
                <p class="text-sm text-gray-600">Подписывайтесь на наш Instagram</p>
              </div>
            </a>
          </div>
        </UCard>
      </div>

      <!-- Карта (заглушка) -->
      <UCard>
        <template #header>
          <h2 class="text-2xl font-semibold">Как нас найти</h2>
        </template>

        <div class="h-64 bg-gray-200 rounded-lg flex items-center justify-center">
          <p class="text-gray-500">Карта будет здесь</p>
        </div>
      </UCard>
    </div>
  </UContainer>
</template>

<script setup lang="ts">
useHead({
  title: 'Контакты - Массажный кабинет',
  meta: [
    { name: 'description', content: 'Свяжитесь с нами для записи на прием' }
  ]
})
</script>
