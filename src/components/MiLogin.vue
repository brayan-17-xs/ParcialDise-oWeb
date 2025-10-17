<!-- <template>
  <div class="wrapper">
    <div class="title-bar">
      <span class="red"></span>
      <span class="yellow"></span>
      <span class="green"></span>
    </div>

    <form @submit.prevent="handleSubmit">
      <h1>LOGIN</h1>

      <div class="input-box">
        <input
          type="text"
          placeholder="Username"
          v-model="username"
          required
        />
        <i class="bx bx-user"></i>
      </div>

      <div class="input-box">
        <input
          type="password"
          placeholder="Password"
          v-model="password"
          required
        />
        <i class="bx bx-lock"></i>
      </div>

      <div class="remember-forgot">
        <label>
          <input type="checkbox" v-model="remember" />
          Recordarme
        </label>
        <a href="#">¿Olvidaste tu contraseña?</a>
      </div>

      <button type="submit" class="btn">Iniciar Sesión</button>

      <div class="register-link">
        <p>
          ¿Aún no tienes una cuenta?
          <a href="#">Registrarse</a>
        </p>
      </div>
    </form>
  </div>
</template>

<script setup>
import { ref } from "vue";

const username = ref("");
const password = ref("");
const remember = ref(false);

function handleSubmit() {
  // Aquí puedes manejar el login, por ejemplo, enviar datos a un API
  console.log({
    username: username.value,
    password: password.value,
    remember: remember.value,
  });

  // Ejemplo: enviar con fetch o axios, etc.
  // También podrías redirigir o mostrar mensajes según la respuesta
}
</script>

<style scoped>
/* Puedes pegar aquí el contenido de estilos.css o ajustarlo */
</style> -->
<template>
  <div class="wrapper">
    <div class="title-bar">
      <span class="red"></span>
      <span class="yellow"></span>
      <span class="green"></span>
    </div>

    <form @submit.prevent="handleSubmit">
      <h1>LOGIN</h1>

      <div class="input-box">
        <input
          type="text"
          placeholder="Username"
          v-model="username"
          required
        />
        <i class="bx bx-user"></i>
      </div>

      <div class="input-box">
        <input
          type="password"
          placeholder="Password"
          v-model="password"
          required
        />
        <i class="bx bx-lock"></i>
      </div>

      <div class="remember-forgot">
        <label>
          <input type="checkbox" v-model="remember" />
          Recordarme
        </label>
        <a href="#">¿Olvidaste tu contraseña?</a>
      </div>

      <button type="submit" href="inicio" class="btn">Iniciar Sesión</button>

      <div class="register-link">
        <p>
          ¿Aún no tienes una cuenta?
          <a href="#">Registrarse</a>
        </p>
      </div>
    </form>
  </div>
</template>

<script>
export default {
  name: 'MiLogin',
}
</script>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Montserrat', sans-serif;
}

body {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    background: url('@/assets/fondo.jpg') no-repeat center center/cover;
    background-size: cover;
    background-position: center;
}

.wrapper {
    width: 420px;
    background: rgba(0, 0, 0, 0.6);
    backdrop-filter: blur(10px);
    border-radius: 15px;
    padding: 30px 40px;
    color: white;
    box-shadow: 0 0 30px rgba(0, 0, 0, 0.6);
    position: relative;
}
.title-bar {
    display: flex;
    gap: 8px;
    position: absolute;
    top: 10px;
    left: 15px;
}

.title-bar span {
    width: 12px;
    height: 12px;
    border-radius: 50%;
    display: inline-block;
}

.title-bar .red { background: #ff5f56; }
.title-bar .yellow { background: #ffbd2e; }
.title-bar .green { background: #27c93f; }

.wrapper h1 {
    font-size: 36px;
    text-align: center;
    margin-bottom: 30px;
}

.wrapper .input-box {
    position: relative;
    width: 100%;
    height: 50px;
    margin: 20px 0;
}

.input-box input {
    width: 100%;
    height: 100%;
    background: rgba(255, 255, 255, 0.1);
    border: 1px solid rgba(255, 255, 255, 0.4);
    border-radius: 50px;
    outline: none;
    font-size: 16px;
    color: white;
    padding: 0 45px 0 20px;
}

.input-box input::placeholder {
    color: white;
}

.input-box i {
    position: absolute;
    right: 20px;
    top: 50%;
    transform: translateY(-50%);
    font-size: 20px;
}

.wrapper .remember-forgot {
    display: flex;
    justify-content: space-between;
    font-size: 14px;
    margin: 10px 0 20px;;
}

.remember-forgot label input {
    accent-color: white;
    margin-right: 5px;
}

.remember-forgot a {
    color: white;
    text-decoration: none;;
}

.remember-forgot a:hover {
    text-decoration: underline;
}

.wrapper .btn {
    width: 100%;
    height: 45px;
    background: white;
    color: black;
    border: none;
    border-radius: 50px;
    cursor: pointer;
    font-weight: bold;
    font-size: 16px;
    margin-top: 10px;
}

.wrapper .btn:hover {
    background: #f0f0f0d1;
}

.wrapper .register-link {
    text-align: center;
    margin-top: 20px;
    font-size: 14px;
}

.register-link p a {
    color: white;
    text-decoration: none;
    font-weight: bold;;
}

.register-link p a:hover {
    text-decoration: underline;
}
</style>