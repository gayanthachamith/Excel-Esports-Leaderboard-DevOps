<template>
  <div class="top-three">
    <div v-for="(player, index) in players":key="player.Username" class="top-card":class="'rank-' + (index + 1)">
      <div class="badge">
      #{{ index + 1 }}
      </div>

      <!-- Username icon -->
      <div class="avatar">
        {{ player.Username.charAt(0).toUpperCase() }}
      </div>

      <h2>{{ player.Name}}</h2>
      <p>@{{ player.Username}}</p>
      <h3>{{ player.Elo}} Elo</h3>
    </div>
  </div>
</template>

<script setup>
defineProps({
  players: Array
})
</script>

<style scoped>
.top-three {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 18px;
  margin-bottom: 30px;
}

.top-card {
  background: rgba(255,255,255,0.08);
  padding: 22px;
  border-radius: 16px;
  text-align: center;
}

.rank-1 { border: 2px solid gold; }
.rank-2 { border: 2px solid silver; }
.rank-3 { border: 2px solid #cd7f32; }

.avatar {
  width: 70px;
  height: 70px;
  margin: auto;
  margin-bottom: 10px;
  border-radius: 50%;
  background: #334155;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 26px;
  font-weight: bold;
}
</style>