<template>
  <div class="home">
    <MiLogin></MiLogin>
    
  </div>
</template>

<script>
import MiLogin from '@/components/MiLogin.vue';

export default {
  name: 'HomeView',
  components: {
    MiLogin,
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.cards{
  margin: 2rem auto;
  width: 80%;
}
</style>