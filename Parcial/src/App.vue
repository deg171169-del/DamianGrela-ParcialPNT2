<template>
  <div id="app" style="font-family: Arial, sans-serif; max-width: 400px; margin: auto; padding: 20px;">
    <h2>Conversor de Temperatura</h2>
    <TemperatureConverter />
  </div>
</template>

<script>
import TemperatureConverter from './components/TemperatureConverter.vue';

export default {
  name: 'App',
  components: {
    TemperatureConverter
  }
};
</script>

<style>

</style>