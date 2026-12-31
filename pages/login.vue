<template>
  <v-container>
    <v-text-field label="username:" class="col-4 form-control" v-model="loginService.item.username" />
    <v-text-field label="password:" type="password" v-model="loginService.item.password" />
    <v-btn class="btn btn-primary" @click="login()">Login</v-btn>
  </v-container>
</template>

<script setup lang="ts">
  const loginService = ref(container.resolve(LoginService));
  const loggedIn = useCookie('userid');

  const login = async () => {
    const userid = await loginService.value.login();
    if (userid) {
      loggedIn.value = userid;
      GlobalVars.userid = userid;
      window.location.href = '/';
    }
  };
</script>

<style>
</style>
