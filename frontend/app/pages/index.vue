<!-- Mike Matseane u22639790 -->

<!-- Html -->
<template>
    <div id="main">
        <h1>Everything Music - Blog</h1>

        <div class="filter">
            <!-- filter -->
            <label>Filter by category</label>

            <!-- dropdown -->
            <select v-model="selectedCategory">
                <option value="">All</option>

                <option v-for="category in categories" :key="category" :value="category">
                    {{ category }}
                </option>
            </select>
        </div>

        <section>
            <!-- <article v-for="post in filteredPosts" :key="post.id">
                <h2>{{ post.title }}</h2>

                <p>Author: {{ post.author }}</p>
                <p>Category: {{ post.category }}</p>
                <p>Content: {{ getSnippet(post.content) }}...</p>

                <NuxtLink :to=" '/blog/' + post.documentId">Read more</NuxtLink>

            </article> -->

            <!-- Component -->
            <BlogCard v-for="post in filteredPosts" :key="post.id" :post="post" :showSnippet="true"/>
        </section>
    </div>
</template>

<!-- Javascript -->
<script setup>
    import {ref, computed, onMounted} from 'vue'

    const posts = ref([])
    const selectedCategory = ref('')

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

    const categories = computed(() => {
        return [... new Set(posts.value.map(post =>post.category))]
    })

    const filteredPosts = computed(() => {
        if (selectedCategory.value === '') {
            return posts.value
        }
        return posts.value.filter(post => post.category === selectedCategory.value)
    })

    function getSnippet(content) {
        if(!content) {
            return ''
        }

        return content.substring(0, 100)
    }

</script>

<!-- CSS -->
<style>
    section {
        display:grid;
        grid-template-columns: 1fr 1fr;
        gap:20px;
        margin-top: 20px;;
    }

    h1 {
        text-align:center;
    }

    .filter {
        margin: 20px;
    }
</style>