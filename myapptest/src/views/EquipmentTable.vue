<template>
  <div class="container">
    <h1>ระบบเบิกอุปกรณ์</h1>

    <div v-if="loading">กำลังโหลดข้อมูล...</div>
    <div v-else-if="error">{{ error }}</div>

    <table v-else>
      <thead>
        <tr>
          <th>ชื่อ-นามสกุล</th>
          <th>แผนก</th>
          <th>รายการอุปกรณ์</th>
          <th>จำนวน</th>
          <th>วันที่เบิก</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, index) in equipment" :key="index">
          <td>{{ item.name }}</td>
          <td>{{ item.dept }}</td>
          <td>{{ item.listequip }}</td>
          <td>{{ item.qty }}</td>
          <td>{{ item.tdate }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const equipment = ref([])
const loading = ref(true)
const error = ref(null)

onMounted(async () => {
  try {
    const res = await fetch('http://localhost:5678/webhook/equipment')
    const data = await res.json()
    equipment.value = data
  } catch (err) {
    error.value = 'ไม่สามารถโหลดข้อมูลได้'
  } finally {
    loading.value = false
  }
})
</script>

<style scoped>
.container {
  max-width: 900px;
  margin: 40px auto;
  padding: 0 20px;
  font-family: 'Sarabun', sans-serif;
}

h1 {
  text-align: center;
  color: #2c3e50;
  margin-bottom: 24px;
}

table {
  width: 100%;
  border-collapse: collapse;
}

th, td {
  border: 1px solid #ddd;
  padding: 12px;
  text-align: left;
}

th {
  background-color: #4CAF50;
  color: white;
}

tr:nth-child(even) {
  background-color: #f9f9f9;
}
</style>