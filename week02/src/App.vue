<script setup>
import { ref } from 'vue'
import Login from './components/Login.vue'
import Products from './components/Products.vue'

const isLoggedIn = ref(false);

</script>

<template>
    <Login v-if="!isLoggedIn" @login-success="isLoggedIn = true" />
    <Products v-else />
</template>
