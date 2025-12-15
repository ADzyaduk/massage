<template>
  <UFooter>
    <template #top>
      <UContainer>
        <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
          <!-- Контактная информация -->
          <div>
            <h3 class="text-lg font-semibold mb-4">Контакты</h3>
            <div class="space-y-2">
              <p class="flex items-center gap-2">
                <UIcon name="i-heroicons-phone" class="w-5 h-5" />
                <span>+7 (XXX) XXX-XX-XX</span>
              </p>
              <p class="flex items-center gap-2">
                <UIcon name="i-heroicons-map-pin" class="w-5 h-5" />
                <span>Адрес будет указан здесь</span>
              </p>
            </div>
          </div>

          <!-- Навигация -->
          <div>
            <h3 class="text-lg font-semibold mb-4">Навигация</h3>
            <ul class="space-y-2">
              <li>
                <NuxtLink to="/" class="hover:underline">Главная</NuxtLink>
              </li>
              <li>
                <NuxtLink to="/services" class="hover:underline">Услуги</NuxtLink>
              </li>
              <li>
                <NuxtLink to="/about" class="hover:underline">О нас</NuxtLink>
              </li>
              <li>
                <NuxtLink to="/contacts" class="hover:underline">Контакты</NuxtLink>
              </li>
            </ul>
          </div>

          <!-- Социальные сети -->
          <div>
            <h3 class="text-lg font-semibold mb-4">Мы в соцсетях</h3>
            <div class="flex gap-4">
              <a href="#" target="_blank" rel="noopener noreferrer" class="hover:opacity-80">
                <UIcon name="i-simple-icons-telegram" class="w-6 h-6" />
              </a>
              <a href="#" target="_blank" rel="noopener noreferrer" class="hover:opacity-80">
                <UIcon name="i-simple-icons-whatsapp" class="w-6 h-6" />
              </a>
              <a href="#" target="_blank" rel="noopener noreferrer" class="hover:opacity-80">
                <UIcon name="i-simple-icons-instagram" class="w-6 h-6" />
              </a>
            </div>
          </div>
        </div>
      </UContainer>
    </template>

    <template #left>
      <p class="text-muted text-sm">
        &copy; {{ new Date().getFullYear() }} Массажный кабинет. Все права защищены.
      </p>
    </template>
  </UFooter>
</template>

<script setup lang="ts">
</script>
