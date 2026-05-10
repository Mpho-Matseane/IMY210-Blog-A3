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
  }

  nav {
    padding: 15px;
    background-color:#0e0d0d;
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