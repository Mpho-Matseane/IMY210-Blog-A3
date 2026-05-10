<!-- Mike Matseane u22639790 -->

<!-- Html -->
<template>
        <div id="main">
        <h1>Search Blog Posts</h1>

        
        <input v-model="searchedText" type="text" placeholder="search by title or author">

        <section>
            <!-- <article v-for="post in searchedPosts" :key="post.id">
                <h2>{{ post.title }}</h2>

                <p>Author: {{ post.author }}</p>
                <p>Category: {{ post.category }}</p>

                <NuxtLink :to=" '/blog/' + post.documentId">Read more</NuxtLink>

            </article> -->

            <!-- Component -->
             <BlogCard v-for="post in searchedPosts" :key="post.id" :post="post" :showSnippet="false"/>
        </section>
    </div>
</template>

<!-- Javascript -->
<script setup>
    import {ref, computed, onMounted} from 'vue'

    const posts = ref([])
    const searchedText = ref('')

    // fetch API Data
    onMounted(async () => {
        try {
            const response = await fetch('http://localhost:1337/api/blog-posts')
            const data = await response.json()

            posts.value = data.data
        } catch(err) {
            console.log(err)
        }
    })

    const searchedPosts = computed(() => {
        return posts.value.filter(post => {
            const title = post.title.toLowerCase()
            const author = post.author.toLowerCase()
            const search = searchedText.value.toLowerCase()

            // return match
            return title.includes(search) || author.includes(search)
        })
    })
</script>

<!-- CSS -->
<style>
    h1 {
        text-align:center;
    }
    input {
        padding:10px;
        border-radius:20px;
        text-align:center;
        margin:20px
    }

    section {
        display:grid;
        grid-template-columns: 1fr 1fr;
        gap:20px;
        margin-top: 20px;;
    }
</style>