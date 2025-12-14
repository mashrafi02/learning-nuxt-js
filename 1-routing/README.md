to work with routing first we need to make a folder called "pages" in our "app" directory

then need to add the "<NuxtPage />" component in the app.vue file




* in the "pages" directory there should be only one "index.vue" file and this file will show the content of the home page.

* for other pages you can either make .vue files by their names or make directory by their names and create index.vue in each directory



pages folder structure

pages
|__index.vue
|__about.vue
|__contact.vue


or


pages
|__index.vue
|__about
|   |__index.vue
|__contact
    |__index.vue


* I'll prefer the second appreoach if there are nested routes for better maintainability and readabilty


pages
|__index.vue
|__about
|   |__index.vue
|__contact
|   |__index.vue
|__user
    |__index.vue
    |__profile.vue
    |__settings.vue

* you can also use the folder method for nested routes



* for dynamic routes you have two approaches like the static routes above. file approach and folder approach

file approach ---->  just name the file like this [id].vue , [number].vue
folder approach ----> just name the folder like this [id], then inside the folder make an index.vue


* in the both approach you can also add prefix to your route parameters by making the folder like this ----> user-[id] or user-[name].vue

pages
|__index.vue
|__about
|   |__index.vue
|__contact
|   |__index.vue
|__user
|    |__index.vue
|    |__profile.vue
|    |__settings.vue
|__product-[id]
    |__index.vue
    |__[name].vue


* to get the values of the parameteres use {{ $route.params.id }} in in template
or use the "useRoute" hook in the script tag like this 

const routes = useRoute();
console.log(routes.params.id);
console.log(routes.params.name);


* if you create a file like this [...name].vue. this page will show for any route address like this. let's assume this file is in cars folder. so the file will show for these routes

/cars
/cars/anything
/cars/anything/anything

and goes on. and to catch this kinds of params use this 

{{ $route.params.name }} or routes.params.name in script