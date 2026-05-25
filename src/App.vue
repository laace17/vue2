<template>
  <div class="form-container">
    <h1>Форма регистрации</h1>

    <div class="input-group">
      <input v-model="name" placeholder="Ваше имя" />
      <input type="email" v-model="email" placeholder="Email" />
    </div>

    <button class="submit-btn" @click="showData">Показать данные</button>

    <div class="checkbox-group">
      <label>
        <input type="checkbox" v-model="showMessage" />
        Показать приветствие
      </label>
    </div>
    <p v-if="showMessage" class="welcome-text">
      Добро пожаловать, {{ name || 'незнакомец' }}!
    </p>

    <div class="radio-section">
      <h3>Любимый язык программирования:</h3>
      <div class="radio-group">
        <label>
          <input type="radio" value="JavaScript" v-model="favoriteLang" />
          JavaScript
        </label>
        <label>
          <input type="radio" value="Python" v-model="favoriteLang" />
          Python
        </label>
        <label>
          <input type="radio" value="Java" v-model="favoriteLang" />
          Java
        </label>
      </div>
      <p class="result-text">Вы выбрали: <strong>{{ favoriteLang }}</strong></p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('')
const email = ref('')
const showMessage = ref(false)
const favoriteLang = ref('JavaScript')

const showData = () => {
  console.log('Имя:', name.value)
  console.log('Email:', email.value)
  alert(`Данные в консоли:\nИмя: ${name.value}\nEmail: ${email.value}`);
}
</script>

<style scoped>
.form-container {
  max-width: 400px;
  margin: 40px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background: #f4f4f9;
  border-radius: 8px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  color: #333;
  font-size: 24px;
}

.input-group {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-bottom: 15px;
}

input[type="text"],
input[type="email"] {
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 16px;
}

.submit-btn {
  width: 100%;
  padding: 10px;
  background-color: #42b883;
  color: white;
  border: none;
  border-radius: 4px;
  font-size: 16px;
  cursor: pointer;
  margin-bottom: 20px;
}

.submit-btn:hover {
  background-color: #35495e;
}

.checkbox-group, .radio-section {
  margin-top: 15px;
}

.radio-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
}

.welcome-text {
  color: #42b883;
  font-weight: bold;
}

.result-text {
  margin-top: 10px;
  padding: 10px;
  background: #e8f5e9;
  border-radius: 4px;
}
</style>