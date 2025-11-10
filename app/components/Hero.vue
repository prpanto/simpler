<script setup lang="ts">
import { Badge } from "@/components/ui/badge";
import { Button, type ButtonVariants } from "@/components/ui/button";

interface Data {
  badge: string;
  title: string;
  description: string;
  primaryButton: {
    variant: ButtonVariants["variant"];
    text: string;
    icon: {
      name: string;
      position: string;
    };
  };
  secondaryButton: {
    variant: ButtonVariants["variant"];
    text: string;
    icon: {
      name: string;
      position: string;
    };
  };
  image: {
    src: string;
    alt: string;
  };
}

const data: Data = {
  badge: "Just released v1.0.0",
  title: "Build better websites faster",
  description: "Explore a collection of blocks and components, ready to preview and copy. Streamline your development workflow with easy-to-implement examples.",
  primaryButton: {
    variant: "default",
    text: "Get Started",
    icon: {
      name: "lucide:arrow-up-right",
      position: "end"
    }
  },
  secondaryButton: {
    variant: "outline",
    text: "Watch Video",
    icon: {
      name: "lucide:circle-play",
      position: "start"
    }
  },
  image: {
    src: "/images/placeholder.svg",
    alt: "Hero Image"
  }
};
</script>

<template>
  <section id="home" class="min-h-screen w-full flex items-center justify-center overflow-hidden">
    <div class="max-w-(--breakpoint-xl) w-full flex flex-col lg:flex-row mx-auto items-center justify-between gap-y-14 gap-x-10 px-6 py-12 lg:py-0">
      <div class="max-w-xl">
        <Badge class="rounded-full py-1 border-none">{{ data.badge }}</Badge>
        <h1 class="mt-6 max-w-[20ch] text-3xl sm:text-5xl lg:text-[2.75rem] xl:text-5xl font-bold leading-[1.2]! tracking-tight">{{ data.title }}</h1>
        <p class="mt-6 max-w-[60ch] sm:text-lg">{{ data.description }}</p>

        <div class="mt-12 flex flex-col sm:flex-row items-center gap-4">
          <Button
            v-if="data.primaryButton"
            :variant="data.primaryButton.variant"
            size="lg"
            class="w-full sm:w-auto rounded-full text-base"
          >
            <Icon v-if="data.primaryButton.icon && data.primaryButton.icon.position === 'start'"" :name="data.primaryButton.icon.name" size="22" />
            {{ data?.primaryButton.text }}
            <Icon v-if="data.primaryButton.icon && data.primaryButton.icon.position === 'end'" :name="data.primaryButton.icon.name" size="22" />
          </Button>

          <Button
            v-if="data.secondaryButton"
            :variant="data.secondaryButton.variant"
            size="lg"
            class="w-full sm:w-auto rounded-full text-base"
          >
            <Icon v-if="data.secondaryButton.icon && data.secondaryButton.icon.position === 'start'" :name="data.secondaryButton.icon.name" size="22" />
            {{ data?.secondaryButton.text }}
            <Icon v-if="data.secondaryButton.icon && data.secondaryButton.icon.position === 'end'" :name="data.secondaryButton.icon.name" size="22" />
          </Button>
        </div>
      </div>

      <div class="relative lg:max-w-lg xl:max-w-xl w-full bg-accent rounded-xl aspect-square">
        <NuxtImg
          :src="data.image.src"
          :alt="data.image.alt"
          class="object-cover rounded-xl"
        />
      </div>
    </div>
  </section>
</template>
