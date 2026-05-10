<!-- Mike Matseane u22639790 -->

<!-- Html -->
<template>
    <div id="main">

        <section>
            <article v-if="post">
                <h2>{{ post.title }}</h2>

                <p>Author: {{ post.author }}</p>
                <p>Category: {{ post.category }}</p>
                
                <!-- display markdown content as proper HTML -->
                <div v-html="renderedContent"></div>
            </article>

            <p v-else>Loading post...</p>
        </section>
    </div>
</template>

<!-- Javascript -->
<script setup>
    import {ref, computed, onMounted} from 'vue'
    import {marked} from 'marked'

    const route = useRoute()
    const post = ref(null)

    // fetch API Data
    onMounted(async () => {
        try {
            const response = await fetch('http://localhost:1337/api/blog-posts/' + route.params.id)
            const data = await response.json()

            post.value = data.data
        } catch(err) {
            console.log(err)
        }
    })

    const renderedContent = computed(() => {
        if (!post.value || !post.value.content) {
            return ''
        } return marked(post.value.content)
    })
</script>

<!-- CSS -->
<style scoped>
    article {
        padding:40px 20px;
        margin: 20px;
        background-color:rgb(22, 22, 22);
        color:#ddd;
    }
</style>