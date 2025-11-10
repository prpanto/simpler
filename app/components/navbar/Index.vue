<script setup lang="ts">
import Logo from "@/components/Logo.vue";
import { Button } from "@/components/ui/button";
import { useColorMode } from "@vueuse/core";
import { Moon, Sun } from "lucide-vue-next";

const mode = useColorMode();

const navigation = [
  {
    title: "Home",
    to: "#home"
  },
  {
    title: "Features",
    to: "#features"
  },
  {
    title: "FAQ",
    to: "#faq"
  },
  {
    title: "Testimonials",
    to: "#testimonials"
  },
  {
    title: "Pricing",
    to: "#pricing"
  }
];
</script>

<template>
  <nav class="fixed top-0 z-50 w-full h-16 bg-background border-b border-accent">
    <div class="h-full flex items-center justify-between max-w-(--breakpoint-xl) mx-auto px-4 sm:px-6">
      <Logo />

      <!-- Desktop Menu -->
      <NavbarMenu class="hidden md:block" :navigation />

      <div class="flex items-center gap-3">
        <Button variant="outline" @click="mode = mode === 'light' ? 'dark' : 'light'">
          <Moon v-if="mode === 'light'" />
          <Sun v-else />
        </Button>
        
        <Button variant="outline" class="hidden sm:inline-flex">Sign In</Button>
        <Button class="hidden sm:inline-flex">Get Started</Button>

        <!-- Mobile Menu -->
        <div class="md:hidden">
          <NavbarSheet :navigation />
        </div>
      </div>
    </div>
  </nav>
</template>