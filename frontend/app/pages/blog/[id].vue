<!-- Mike Matseane u22639790 -->

<!-- Html -->
<template>
    <div id="main">

        <section>
            <article v-if="post">
                <h2>{{ post.title }}</h2>

                <p>Author: {{ post.author }}</p>
                <p>Category: {{ post.category }}</p>
                
                <div class="content-area">
                    <p>{{post.content}}</p>
                </div>
            </article>

            <p v-else>Loading post...</p>
        </section>
    </div>
</template>

<!-- Javascript -->
<script setup>
    import {ref, onMounted} from 'vue'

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
</script>

<!-- CSS -->
<style>

</style>