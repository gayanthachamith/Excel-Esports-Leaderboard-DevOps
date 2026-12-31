<template>
<header class = "hero">
<h1> Excel Esports leaderboard</h1>
<p>Top players ranked by Elo rating</p>
</header>
</template>

<script setup>

</script>

<style scoped>
.hero {
  text-align: center;
  padding: 40px 20px 20px;
}

.hero h1 {

  margin-bottom: 10px;
  font-size: 2.5rem;
  font-weight: 800;
  letter-spacing:0.5px;
}

.hero p {
  font-size: 1rem;
  color: #cbd5e1;
}

@media (max-width: 768px) {
  .hero h1 {
    font-size: 1.8rem;
  }
  .hero{
    padding: 28px 16px 20px;
  }
}
</style>