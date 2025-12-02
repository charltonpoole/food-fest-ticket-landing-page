<template>
  <div :class="[{ dark: darkMode }]">
    <div class="container">

      <Header 
        title="Tech Conference 2025" 
        description="Choose your ticket tier"
      />

      <DarkModeToggle v-model="darkMode" />

      <select v-model="sortOption" class="button" style="margin: 1rem 0;">
        <option value="price_low">Sort: Price Low → High</option>
        <option value="price_high">Sort: Price High → Low</option>
      </select>

      <div class="tickets">
        <TicketCard  
          v-for="tier in sortedTickets" 
          :key="tier.id" 
          :ticket="tier" 
          @update-favourite="toggleFavourite"
        >
          <!-- Show featured ticket -->
          <FeaturedTicket v-if="tier.featured" />
        </TicketCard>
      </div>

    </div>
  </div>
</template>

<script>
import { ref, computed } from 'vue';
import Header from './components/Header.vue';
import TicketCard from './components/TicketCard.vue';
import FeaturedTicket from './components/FeaturedTicket.vue';
import DarkModeToggle from './components/DarkModeToggle.vue';
import { ticketTiers } from './tickets.js';

export default {
  components: { Header, TicketCard, FeaturedTicket, DarkModeToggle },

  setup() {
    const darkMode = ref(false);
    const sortOption = ref("price_low");
    const tickets = ref(ticketTiers);

    const sortedTickets = computed(() => {
      return [...tickets.value].sort((a, b) => {
        if (sortOption.value === "price_low") return a.price - b.price;
        if (sortOption.value === "price_high") return b.price - a.price;
      });
    });

    function toggleFavourite(id) {
      const ticket = tickets.value.find(t => t.id === id);
      ticket.favourite = !ticket.favourite;
    }

    return {
      darkMode,
      tickets,
      sortOption,
      sortedTickets,
      toggleFavourite
    };
  }
}
</script>

<style>
.tickets {
  display: grid;
  gap: 1rem;
}
</style>

