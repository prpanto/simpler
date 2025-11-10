<script setup lang="ts">
import { Button } from "@/components/ui/button";
import {
  Sheet,
  SheetContent,
  SheetTrigger,
} from "@/components/ui/sheet";
import { Menu } from "lucide-vue-next";
import Logo from "@/components/Logo.vue";

defineProps<{
  navigation: {
    title: string;
    to: string;
  }[];
}>()
</script>

<template>
  <Sheet>
    <SheetTrigger asChild>
      <Button variant="outline" size="icon">
        <Menu />
      </Button>
    </SheetTrigger>

    <SheetContent>
      <Logo />
      <NavbarMenu :navigation />

      <div class="mt-8 space-y-4">
        <Button variant="outline" class="w-full sm:hidden">Sign In</Button>
        <Button class="w-full sm:hidden">Get Started</Button>
      </div>
    </SheetContent>
  </Sheet>
</template>
