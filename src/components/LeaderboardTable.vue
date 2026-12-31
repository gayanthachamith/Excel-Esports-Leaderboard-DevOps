<template>
  <div class="leaderboard-card">
    <table class="leaderboard-table">
      <thead>
        <tr>
          <th>Rank</th>
          <th>Player</th>
          <th>Username</th>
          <th>Elo</th>
        </tr>
      </thead>

      <tbody v-if="users.length > 0">
        <tr v-for="(user, index) in users" :key="user.Username">
          <td>#{{ index + 1 }}</td>

          <td class="player-name">
            {{ user.Name }}
          </td>

          <td>@{{ user.Username }}</td>

          <td class="elo">
            {{ user.Elo }}
          </td>
        </tr>
      </tbody>

            <tbody v-else>
        <tr>
          <td class="empty-state" colspan="4" role="status">
            <strong>No players match your search.</strong>
            <p>Try a different search term.</p>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
defineProps({
  users: {
    type: Array,
    default: () => []
  }
})
</script>

<style scoped>
.leaderboard-card {
  background: rgba(255,255,255,0.08);
  border-radius: 18px;
  overflow: hidden;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  padding: 16px;
}

thead {
  background: rgba(255,255,255,0.08);
}

tbody tr {
  border-top: 1px solid rgba(255,255,255,0.08);
}

tbody tr:hover {
  background: rgba(255,255,255,0.05);
}

.elo {
  color: gold;
  font-weight: bold;
}

.player-name {
  font-weight: bold;
}

.empty-state {
  padding: 28px 16px;
  text-align: center;
  color: rgba(255,255,255,0.78);
}
.empty-state__content p {
  margin: 8px 0 0;
  font-size: 0.9rem;
  opacity: 0.8;
}
.empty-state p {
  margin: 8px 0 0;
  font-size: 0.9rem;
  opacity: 0.8;
}
</style>
