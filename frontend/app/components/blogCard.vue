<!-- Mike Matseane u22639790 -->
<template>
    <article>
        <h2>{{ post.title }}</h2>

        <p>Author: {{ post.author }}</p>
        <p>Category: {{ post.category }}</p>
        <p v-if="showSnippet">Content: {{ getSnippet(post.content) }}...</p>

        <NuxtLink :to="'/blog/' + post.documentId">Read more</NuxtLink>

    </article>
</template>

<script setup>
    const props = defineProps ({
        post:Object,
        showSnippet: Boolean
    })

    function getSnippet(content) {
        if(!content) {
            return ''
        }

        return content.substring(0, 100)
    }
</script>

<style scoped>
    article {
        border: 1px solid #ddd;
        padding:20px;
        margin-top: 20px;
        border-radius: 8px;
    }
</style>
