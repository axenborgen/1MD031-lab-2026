<template>
  <div class="burger-item">
    <h3>{{ burger.name }}</h3>
    <img v-bind:src="burger.url" v-bind:alt="burger.name">
    <ul>
      <li>{{ burger.kCal }} kCal</li>
      <li v-if="burger.lactose">Innehåller <span class="ingredient">laktos</span></li>
      <li v-if="burger.gluten">Innehåller <span class="ingredient">gluten</span></li>
    </ul>
    <p>
      Antal:
      <button type="button" v-on:click="removeBurger">-</button>
      {{ amountOrdered }}
      <button type="button" v-on:click="addBurger">+</button>
    </p>
  </div>
</template>

<script>
export default {
  name: 'OneBurger',
  props: {
    burger: Object
  },
data: function () {
    return {
      amountOrdered: 0
    }
  },
  methods: {
    addBurger: function () {
      this.amountOrdered += 1;
      this.$emit('orderedBurger', {
        name: this.burger.name,
        amount: this.amountOrdered
      });
    },
    removeBurger: function () {
      if (this.amountOrdered > 0) {
        this.amountOrdered -= 1;
        this.$emit('orderedBurger', {
          name: this.burger.name,
          amount: this.amountOrdered
        });
      }
    }
  }
}
</script>

<style scoped>
  .burger-item {
    padding: 20px;
  }

  .burger-item img {
    width: 220px;
    height: 180px;
    object-fit: cover;
  }

  .ingredient {
    font-weight: bold;
  }

  .burger-item button {
  margin: 0 8px;
  padding: 4px 10px;
  }
</style>