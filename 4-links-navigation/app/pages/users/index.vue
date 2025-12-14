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
        something : 'hey....',
        layout:'secondary' // by this you can dynamically use any layout for any page
    })

    useHead(route.meta);

</script>