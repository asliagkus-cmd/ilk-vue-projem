<script setup>
import { ref } from 'vue'

const yeniIs = ref('')
const isler = ref([])

function isEkle() {
  const metin = yeniIs.value.trim()
  if (!metin) return
  isler.value.push({ id: Date.now(), metin, tamamlandi: false })
  yeniIs.value = ''
}

function isSil(id) {
  isler.value = isler.value.filter((is) => is.id !== id)
}
</script>

<template>
  <section class="todo">
    <h2>Yapılacaklar Listesi</h2>
    <form @submit.prevent="isEkle" class="todo-form">
      <input v-model="yeniIs" type="text" placeholder="Yeni bir iş yaz..." />
      <button type="submit">Ekle</button>
    </form>

    <ul>
      <li v-for="is in isler" :key="is.id">
        <label :class="{ tamamlandi: is.tamamlandi }">
          <input type="checkbox" v-model="is.tamamlandi" />
          <span>{{ is.metin }}</span>
        </label>
        <button type="button" @click="isSil(is.id)">Sil</button>
      </li>
    </ul>
  </section>
</template>

<style scoped>
.todo { max-width: 640px; margin: 24px auto; padding: 16px; font-family: Arial, sans-serif; }
.todo-form { display: flex; gap: 8px; margin-bottom: 16px; }
.todo-form input { flex: 1; padding: 8px; }
.todo-form button { padding: 8px 16px; cursor: pointer; }
ul { list-style: none; padding: 0; }
li { display: flex; align-items: center; justify-content: space-between; padding: 8px 0; border-bottom: 1px solid #eee; gap: 8px; }
label { display: flex; align-items: center; gap: 8px; cursor: pointer; }
.tamamlandi span { text-decoration: line-through; opacity: 0.6; }
</style>
