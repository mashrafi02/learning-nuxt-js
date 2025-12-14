<template>
    <h1>this is users page</h1>
</template>


<script setup>

    const route = useRoute();

    definePageMeta({
        title:'users page',
        meta : [
            {name: 'description', description: " some description"}
        ],
        something : 'hey....'
    })

    // definePageMeta is not like useHead or useSeoMeta. it's declaritive fucntion for routes. where you can just set props for the route.
    // if you want to use those props , you'll get the props from the useRoute hook.

    useHead(route.meta);

</script>