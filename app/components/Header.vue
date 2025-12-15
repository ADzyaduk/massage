<template>
  <UHeader title="Массажный кабинет">
    <template #title>
      <NuxtLink to="/" class="text-xl font-bold">
        Массажный кабинет
      </NuxtLink>
    </template>

    <UNavigationMenu :items="navigationItems" />

    <template #body>
      <UNavigationMenu :items="navigationItems" orientation="vertical" class="-mx-2.5" />
    </template>
  </UHeader>
</template>

<script setup lang="ts">
import type { NavigationMenuItem } from '@nuxt/ui'

const route = useRoute()

const navigationItems = computed<NavigationMenuItem[]>(() => [
  {
    label: 'Главная',
    to: '/',
    active: route.path === '/'
  },
  {
    label: 'Услуги',
    to: '/services',
    active: route.path.startsWith('/services')
  },
  {
    label: 'О нас',
    to: '/about',
    active: route.path === '/about'
  },
  {
    label: 'Контакты',
    to: '/contacts',
    active: route.path === '/contacts'
  }
])
</script>
