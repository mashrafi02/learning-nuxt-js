<template>
  <div>
    <NuxtPage />
  </div>
</template>



<script setup>

  // Use useHead when:
  // You need full control
  // You want to add:
  // link tags
  // script tags
  // custom meta tags
  // You are doing non-SEO head manipulation

  useHead({
      title: 'My Nuxt App',
      meta: [
        { name: 'description', content: 'This is a product page' },
        { name: 'author', content: 'Mashrafi' }
      ],
      link: [
        { rel:'stylesheet', href:'https://cdn.jsdelivr.net/npm/bootstrap@5.3.8/dist/css/bootstrap.min.css'}
      ]
    })

  // useHead is reactive.
    

  // useSeoMeta is a shortcut for SEO best practices.
  // Instead of manually writing meta tags, Nuxt does it for you.



  // useSeoMeta({
  //   title: 'Product Page',
  //   description: 'This is a product page',
  //   ogTitle: 'Product Page',
  //   ogDescription: 'This is a product page',
  //   ogImage: '/product.png',
  //   twitterCard: 'summary_large_image'
  // })


</script>