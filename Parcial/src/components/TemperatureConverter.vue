<template>
  <div>
    <label for="celsius">Ingrese Temperatura en C°:</label>
    <input type="number" id="celsius" v-model.number="celsius" />

    <div style="margin-top: 20px;">
      <p :style="{ color: tempColor }">
        Conv Temperatura °F: {{ fahrenheit.toFixed(2) }}°
      </p>
      <p :style="{ color: tempColor }">
        Conv Temperatura °k: {{ kelvin.toFixed(2) }} K
      </p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TemperatureConverter',
  data() {
    return {
      celsius: 0
    };
  },
  computed: {
    fahrenheit() {
      return this.celsius * 9 / 5 + 32;
    },
    kelvin() {
      return this.celsius + 273.15;
    },
    tempColor() {
      if (this.celsius <= 0) {
        return 'blue';
      } else if (this.celsius > 0 && this.celsius < 15) {
        return 'magenta';
      } else {
        return 'red';
      }
    }
  }
};
</script>

<style scoped>

</style>