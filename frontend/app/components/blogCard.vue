<!-- Mike Matseane u22639790 -->
<template>
    <article>
        <h2>{{ post.title }}</h2>

        <p><span>Author:</span> {{ post.author }}</p>
        <p><span>Category:</span> {{ post.category }}</p>
        <p class="content-area" v-if="showSnippet">{{ getSnippet(post.content) }}...</p>

        <NuxtLink class="btn" :to="'/blog/' + post.documentId">Read more</NuxtLink>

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
        padding:40px 20px;
        margin: 20px;
        border-radius: 20px;
        background-color:rgb(22, 22, 22);
        color:#ddd;
    }

    span {
        font-weight:bold;
    }

    .btn {
        background-color:rgb(28, 148, 228);
        padding:10px;
        text-decoration:none;
        border-radius: 20px;
        color:aliceblue;
    }

    .btn:hover {
        background-color:rgb(21, 123, 190);
    }

    .content-area {
        padding:10px;
        margin-bottom:30px;
    }
</style>
