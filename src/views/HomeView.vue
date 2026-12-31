<template>
  <div class="app">

    <AppHeader />
    <main class="container">
      <SearchBar v-model="searchTerm" />
      <div v-if="loading">Loading players...</div>
      <div v-else>
        <TopThree :players="topThree" />
        <LeaderboardTable :users="filteredUsers" />
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'

import AppHeader from '../components/AppHeader.vue'
import SearchBar from '../components/SearchBar.vue'
import TopThree from '../components/TopThree.vue'
import LeaderboardTable from '../components/LeaderboardTable.vue'

const users = ref([])
const loading = ref(true)
const searchTerm = ref('')

onMounted(async () => {
  const response = await fetch('https://test.excel-esports.com/api/users')
  const data = await response.json()


  users.value = data
  loading.value = false
    console.log("API users ", users.value) // testing api data loading 

})

const sortedUsers = computed(() => {
  return [...users.value].sort((a,b)=> b.Elo - a.Elo)
})

const filteredUsers = computed(() => {

  const term = searchTerm.value.toLowerCase()

  if(!term) return sortedUsers.value

  return sortedUsers.value.filter(user =>
    user.Name.toLowerCase().includes(term) ||
    user.Username.toLowerCase().includes(term)
  )

})

const topThree = computed(()=>{
  return filteredUsers.value.slice(0,3)
})
</script>

<style>

.app{
  min-height:100vh;
  background:linear-gradient(135deg,#0f172a,#111827);
  color:white;
}

.container{
  max-width:1100px;
  margin:auto;
  padding:20px;
}

</style>