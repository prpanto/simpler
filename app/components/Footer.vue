<script setup lang="ts">
import { Separator } from "@/components/ui/separator";
import Logo from "@/components/Logo.vue";

const data = {
  slogan: "Design amazing digital experiences that create more happy in the world.",
  items: [
    {
      title: "Product",
      links: [
        { title: "Overview", to: "#" },
        { title: "Features", to: "#" },
        { title: "Solutions", to: "#" },
        { title: "Tutorials", to: "#" },
        { title: "Pricing", to: "#" },
        { title: "Releases", to: "#" }
      ]
    },
    {
      title: "Company",
      links: [
        { title: "About us", to: "#" },
        { title: "Careers", to: "#" },
        { title: "Press", to: "#" },
        { title: "News", to: "#" },
        { title: "Media kit", to: "#" },
        { title: "Contact", to: "#" }
      ]
    },
    {
      title: "Resources",
      links: [
        { title: "Blog", to: "#" },
        { title: "Newsletter", to: "#" },
        { title: "Events", to: "#" },
        { title: "Help centre", to: "#" },
        { title: "Tutorials", to: "#" },
        { title: "Support", to: "#" }
      ]
    },
    {
      title: "Social",
      links: [
        { title: "Twitter", to: "#" },
        { title: "LinkedIn", to: "#" },
        { title: "Facebook", to: "#" },
        { title: "GitHub", to: "#" },
        { title: "AngelList", to: "#" },
        { title: "Dribbble", to: "#" }
      ]
    },
    {
      title: "Legal",
      links: [
        { title: "Terms", to: "#" },
        { title: "Privacy", to: "#" },
        { title: "Cookies", to: "#" },
        { title: "Licenses", to: "#" },
        { title: "Settings", to: "#" },
        { title: "Contact", to: "#" }
      ]
    }
  ],
  copyright: {
    text: "Pro.Pantos",
    to: "https://github.com/prpanto"
  },
  social: [
    { icon: "mdi:twitter", to: "#" },
    { icon: "mdi:codepen", to: "#" },
    { icon: "mdi:twitch", to: "#" },
    { icon: "mdi:github", to: "#" }
  ]
};
</script>

<template>
  <data class="mt-12 sm:mt-20 dark bg-background border-t">
    <div class="max-w-(--breakpoint-xl) mx-auto py-12 grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 lg:grid-cols-5 xl:grid-cols-7 gap-x-8 gap-y-10 px-6">
      <div class="col-span-full xl:col-span-2">
        <Logo />

        <p class="mt-4">{{ data.slogan }}</p>
      </div>

      <div v-for="item in data.items" :key="item.title" class="xl:justify-self-end">
        <h6 class="font-semibold">{{ item.title }}</h6>

        <ul class="mt-6 space-y-4">
          <li v-for="link in item.links" :key="link.title">
            <NuxtLink
              :to="link.to"
              class="text-muted-foreground hover:text-foreground"
            >
              {{ link.title }}
            </NuxtLink>
          </li>
        </ul>
      </div>
    </div>

    <Separator />

    <div class="max-w-(--breakpoint-xl) mx-auto py-8 flex flex-col-reverse sm:flex-row items-center justify-between gap-x-2 gap-y-5 px-6">
      <span class="text-muted-foreground text-center sm:text-start">
        &copy; {{ new Date().getFullYear() }}
        <NuxtLink :to="data.copyright.to" target="_blank" class="text-transparent bg-clip-text bg-linear-to-r to-blue-600 from-sky-400">
          {{ data.copyright.text }}
        </NuxtLink>.
        All rights reserved.
      </span>

      <div class="flex items-center gap-5 text-muted-foreground">
        <NuxtLink
          v-for="item in data.social"
          :key="item.icon"
          :to="item.to"
          target="_blank"
        >
          <Icon :name="item.icon" size="24" />
        </NuxtLink>
      </div>
    </div>
  </data>
</template>
