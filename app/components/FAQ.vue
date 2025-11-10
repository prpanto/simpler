<script setup lang="ts">
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion";

const data = {
  title: "Frequently Asked Questions",
  description: "Quick answers to common questions about our products and services.",
  faqs: [
    {
      question: "What is your return policy?",
      answer: "You can return unused items in their original packaging within 30 days for a refund or exchange. Contact support for assistance.",
    },
    {
      question: "How do I track my order?",
      answer: "Track your order using the link provided in your confirmation email, or log into your account to view tracking details.",
    },
    {
      question: "Do you ship internationally?",
      answer: "Yes, we ship worldwide. Shipping fees and delivery times vary by location, and customs duties may apply for some countries.",
    },
    {
      question: "What payment methods do you accept?",
      answer: "We accept Visa, MasterCard, American Express, PayPal, Apple Pay, and Google Pay, ensuring secure payment options for all customers.",
    },
    {  
      question: "What if I receive a damaged item?",
      answer: "Please contact our support team within 48 hours of delivery with photos of the damaged item. We'll arrange a replacement or refund.",
    },
    {  
      question: "How can I contact customer support?",
      answer: "You can reach our support team via email at support@example.com or through the live chat on our website. We're available 24/7 to assist you.",
    },
  ]
};
</script>

<template>
  <div
    id="faq"
    class="w-full max-w-(--breakpoint-xl) mx-auto py-8 pt-20 px-6"
  >
    <h2 class="md:text-center text-3xl sm:text-4xl md:text-5xl leading-[1.15] font-bold tracking-tighter">{{ data.title }}</h2>
    <p class="mt-1.5 md:text-center sm:text-lg text-muted-foreground">{{ data.description }}</p>

    <div class="min-h-[550px] md:min-h-80 xl:min-h-[300px]">
      <Accordion type="single" collapsible class="mt-8 space-y-4 md:columns-2 gap-4">
        <AccordionItem
          v-for="(faq, index) in data.faqs"
          :key="faq.question"
          :value="`${faq.question}-${index}`"
          class="bg-accent py-1 px-4 rounded-xl border-none mt-0 mb-4 break-inside-avoid"
        >
          
          <AccordionTrigger>{{ faq.question }}</AccordionTrigger>
          
          <AccordionContent class="text-[15px]">{{ faq.answer }}</AccordionContent>
        </AccordionItem>
      </Accordion>
    </div>
  </div>
</template>
