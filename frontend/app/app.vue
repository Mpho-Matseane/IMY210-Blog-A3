<!-- Mike Matseane u22639790 -->
<template>
  <div id="Body">
    <!-- Nav -->
    <nav>
      <NuxtLink to="/">Home</NuxtLink>  
      <NuxtLink to="/search">Search</NuxtLink>  
    </nav>

    <NuxtPage />
  </div>
</template>


<!-- Javascript -->
<script setup>

</script>

<!-- CSS -->
<style>
  #Body {
    font-family:Arial, Helvetica, sans-serif;
    color:aliceblue;
    background-color:#0e0d0d;
    padding:20px
  }

  body {
    margin:0px
  }

  nav {
    padding: 15px;
    background-color:rgb(28, 148, 228);
    border-radius: 20px;
  }

  nav a {
    color:whitesmoke;
    margin-right:20px;
    text-decoration:none;
  }

  nav a:hover {
    text-decoration:underline;
  }
</style>