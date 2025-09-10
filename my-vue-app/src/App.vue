<template>
  <div id="app">
    <h1>Data from API:</h1>
    <pre>{{ apiData }}</pre>
  </div>
</template>

<script>
import axios from 'axios';

export default {
  name: 'App',
  data() {
    return {
      apiData: null
    };
  },
  created() {
    axios.get('https://localhost:5001/weatherforecast')
      .then(response => {
        this.apiData = response.data;
      })
      .catch(error => {
        console.error('There was an error!', error);
      });
  }
};
</script>
