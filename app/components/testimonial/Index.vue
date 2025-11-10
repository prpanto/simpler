<script setup lang="ts">
import type { CarouselApi } from "@/components/ui/carousel";
import { Carousel, CarouselContent, CarouselItem } from "@/components/ui/carousel";
import { cn } from "@/lib/utils";
import { watchOnce } from "@vueuse/core";

const api = ref<CarouselApi>();
const count = ref(0);
const current = ref(0);

function setApi(value: CarouselApi) {
  api.value = value;
}

watchOnce(api, (api) => {
  if (!api) return;

  count.value = api.scrollSnapList().length;
  current.value = api.selectedScrollSnap() + 1;

  api.on("select", () => {
    current.value = api.selectedScrollSnap() + 1;
  });
});

const data = [
  {
    id: 1,
    name: "John Doe",
    designation: "Software Engineer",
    company: "TechCorp",
    testimonial: "This product has completely transformed the way we work. The efficiency and ease of use are unmatched! We were struggling with productivity before, but this tool has streamlined our entire process.",
    avatar: "https://randomuser.me/api/portraits/men/1.jpg"
  },
  {
    id: 2,
    name: "Jane Smith",
    designation: "Product Manager",
    company: "InnovateX",
    testimonial: "An amazing tool that simplifies complex tasks. Highly recommended for professionals in the industry. The intuitive interface makes it easy to onboard new team members, and the automation features save us countless hours every week.",
    avatar: "https://randomuser.me/api/portraits/women/2.jpg"
  },
  {
    id: 3,
    name: "Michael Johnson",
    designation: "UX Designer",
    company: "DesignPro",
    testimonial: "The user experience is top-notch! The interface is clean, intuitive, and easy to navigate. As a designer, I appreciate the attention to detail and well-thought-out UI components. It makes designing and prototyping so much more efficient.",
    avatar: "https://randomuser.me/api/portraits/men/3.jpg"
  },
  {
    id: 4,
    name: "Emily Davis",
    designation: "Marketing Specialist",
    company: "BrandBoost",
    testimonial: "I've seen a significant improvement in our team's productivity since we started using this service. The ability to track performance, analyze data, and collaborate across teams has been a game-changer.",
    avatar: "https://randomuser.me/api/portraits/women/4.jpg"
  },
  {
    id: 5,
    name: "Daniel Martinez",
    designation: "Full-Stack Developer",
    company: "CodeCrafters",
    testimonial: "The best investment we've made! The support team is also super responsive and helpful. As a developer, I appreciate the well-documented API, the flexibility of integrations, and the robust security features.",
    avatar: "https://randomuser.me/api/portraits/men/5.jpg"
  },
  {
    id: 6,
    name: "Sophia Lee",
    designation: "Data Analyst",
    company: "InsightTech",
    testimonial: "This tool has saved me hours of work! The analytics and reporting features are incredibly powerful. I can now generate detailed reports in minutes, which previously took days to compile. helping us make smarter, data-backed decisions.",
    avatar: "https://randomuser.me/api/portraits/women/6.jpg"
  }
];
</script>

<template>
  <div
    id="testimonials"
    class="w-full max-w-(--breakpoint-xl) mx-auto py-12 sm:py-20 px-6"
  >
    <h2 class="mb-8 sm:mb-14 text-4xl md:text-5xl font-bold text-center tracking-tight">
      Testimonials
    </h2>

    <div class="container w-full mx-auto">
      <Carousel
        @init-api="setApi"
      >
        <CarouselContent>
          <CarouselItem v-for="testimonial in data" :key="testimonial.id">
            <TestimonialCard :testimonial />
          </CarouselItem>
        </CarouselContent>
      </Carousel>

      <div class="flex items-center justify-center gap-2">
        <button
          v-for="(_, index) in count" :key="index"
          @click="api?.scrollTo(index)"
          :class="cn(
            'size-3.5 rounded-full border-2',
            { 'bg-primary border-primary': current === index + 1 }
          )"
        />
      </div>
    </div>
  </div>
</template>
