<template>
    <h1> this product by {{ $route.params.id }} and {{ $route.params.name }}</h1>
</template>


<script setup>
    const routes = useRoute();
    console.log(routes.params.id);
    console.log(routes.params.name);
</script>