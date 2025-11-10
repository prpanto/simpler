<script setup lang="ts">
import { Card, CardContent, CardHeader } from "@/components/ui/card";

const data = {
  title: "Boost Your Strategy with Smart Features",
  features: [
    {
      icon: "lucide:goal",
      title: "Identify Opportunities",
      description: "Easily uncover untapped areas to explore and expand your reach effortlessly.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    },
    {
      icon: "lucide:book-check",
      title: "Build Authority",
      description: "Create valuable content that resonates, inspires trust, and positions you as an expert.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    },
    {
      icon: "lucide:chart-pie",
      title: "Instant Insights",
      description: "Gain immediate, actionable insights with a quick glance, enabling fast decision-making.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    },
    {
      icon: "lucide:users",
      title: "Engage with Your Audience",
      description: "Boost audience engagement with interactive features like polls, quizzes, and forms.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    },
    {
      icon: "lucide:folder-sync",
      title: "Automate Your Workflow",
      description: "Streamline your processes by automating repetitive tasks, saving time and reducing effort.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    },
    {
      icon: "lucide:zap",
      title: "Accelerate Growth",
      description: "Supercharge your growth by implementing strategies that drive results quickly and efficiently.",
      image: {
        src: "/images/placeholder.svg",
        alt: "Feature Image"
      }
    }
  ]
};
</script>

<template>
  <section id="features" class="max-w-(--breakpoint-xl) mx-auto w-full py-12 sm:py-20 px-6">
    <h2 class="text-3xl sm:text-4xl md:text-5xl md:leading-14 font-bold tracking-tight sm:max-w-xl sm:text-center sm:mx-auto">
      {{ data.title }}
    </h2>
    <div class="mt-8 sm:mt-14 w-full mx-auto grid md:grid-cols-2 lg:grid-cols-3 gap-x-10 gap-y-12">
      <Card
        v-for="feature in data?.features"
        :key="feature.title"
        class="flex flex-col pb-0 border rounded-xl overflow-hidden shadow-none"
      >
        <CardHeader>
          <Icon :name="feature.icon" size="1.5" class="text-primary" />

          <h4 class="mt-3 text-xl font-bold tracking-tight">
            {{ feature.title }}
          </h4>

          <p class="mt-1 text-muted-foreground text-sm sm:text-[17px]">
            {{ feature.description }}
          </p>
        </CardHeader>

        <CardContent class="mt-auto px-0 pb-0">
          <div class="relative bg-muted h-52 w-full ml-6 rounded-tl-xl aspect-square">
            <NuxtImg
              :src="feature.image.src"
              :alt="feature.image.alt"
              class="size-full object-cover"
            />
          </div>
        </CardContent>
      </Card>
    </div>
  </section>
</template>
