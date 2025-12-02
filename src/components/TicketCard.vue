<template>
  <div class="card">

    <slot></slot> <!-- FeaturedTicket slot -->

    <h2>{{ ticket.name }}</h2>
    <p>Price: R{{ ticket.price }}</p>

    <ul>
      <li v-for="(benefit, index) in ticket.benefits" :key="index">
        {{ benefit }}
      </li>
    </ul>

    <button 
      class="button" 
      @click="$emit('update-favourite', ticket.id)"
      style="margin-right: 1rem;"
    >
      ❤️ {{ ticket.favourite ? 'Unfavourite' : 'Favourite' }}
    </button>

    <button class="button">Buy Now</button>
  </div>
</template>

<script>
export default {
  props: ["ticket"]
};
</script>
