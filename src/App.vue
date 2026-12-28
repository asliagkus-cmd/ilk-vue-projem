<script setup>
const ad = 'Aslı Hira Ağkuş'
const tanitim =
  'Bilgisayar alanında kendimi geliştirmeye çalışan bir öğrenciyim. Web geliştirme, Vue ve ekip içi Git/GitHub iş akışlarını öğreniyorum.'
const konular = [
  'Vue.js bileşen yapısı ve reaktif veri yönetimi',
  'Git branch, pull request ve kod inceleme (code review) süreçleri',
  'REST API ile backend-frontend bağlantısı kurma'
]
</script>

<template>
  <main class="container">
    <h1>Merhaba, ben {{ ad }}</h1>
    <p>{{ tanitim }}</p>

    <h2>Öğrenmek İstediğim Konular</h2>
    <ul>
      <li v-for="(konu, index) in konular" :key="index">
        {{ konu }}
      </li>
    </ul>
  </main>
</template>

<style scoped>
.container {
  max-width: 640px;
  margin: 40px auto;
  padding: 24px;
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

h1 {
  color: #2c3e50;
}

ul {
  padding-left: 20px;
}
</style>
