<template>
  <div id="app">
    <UserLogin v-if="!isLoggedIn" @loginSuccess="isLoggedIn = true" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
    <UserDashboard  v-else @logout="isLoggedIn = false" /><!-- SOAL: tambahkan tag html sebelum directive berupa variabel yang di import di bagian script-->
  </div>
</template>

<script>
import UserLogin from '/src/Components/UserLogin.vue';
import UserDashboard from '/src/Components/UserDashboard.vue';

export default {
  name: 'App',
  components: {
    UserLogin,
    UserDashboard,
  },
  data() {
    return {
      isLoggedIn: false
    };
  }
};
</script>

<style>
body {
  font-family: Arial, sans-serif;
}
</style>