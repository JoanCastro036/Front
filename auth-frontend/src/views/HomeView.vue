<template>
  <div class="home-container">
    <div class="home-card">
      <h1>Bienvenido</h1>
      <p class="subtitle">Sistema de Autenticación con Vue.js y NestJS</p>

      <div class="features">
        <div class="feature">
          <span class="icon">/</span>
          <span>Autenticación JWT</span>
        </div>
        <div class="feature">
          <span class="icon">/</span>
          <span>Rutas Protegidas</span>
        </div>
        <div class="feature">
          <span class="icon">/</span>
          <span>Vue 3 + Vite</span>
        </div>
      </div>

      <!-- Botones según estado de autenticación -->
      <div class="actions">
        <!-- Si NO está autenticado -->
        <template v-if="!isAuthenticated">
          <router-link to="/login" class="btn btn-primary">
            Iniciar Sesión
          </router-link>
          <router-link to="/register" class="btn btn-secondary">
            Crear Cuenta
          </router-link>
        </template>
        
        <!-- Si ESTÁ autenticado -->
        <template v-else>
          <router-link to="/profile" class="btn btn-primary">
            Ver Mi Perfil
          </router-link>
          <button @click="handleLogout" class="btn btn-secondary">
            Cerrar Sesión
          </button>
        </template>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import authService from '../services/authService'

const router = useRouter()

// Propiedad computada para verificar autenticación
// Se actualiza automáticamente cuando cambia el estado
const isAuthenticated = computed(() => authService.isAuthenticated())

const handleLogout = () => {
  authService.logout()
  // Forzar recarga para actualizar el estado
  router.go(0)
}
</script>

<style scoped>
.home-container {
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: #000000;
  padding: 20px;
}

.home-card {
  background: #111111;
  padding: 50px;
  border-radius: 4px;
  box-shadow: 0 0 20px rgba(0, 255, 0, 0.2);
  text-align: center;
  max-width: 500px;
  width: 100%;
  border: 1px solid #333;
}

h1 {
  font-size: 36px;
  margin-bottom: 8px;
  color: #00ff00;
  text-transform: uppercase;
  letter-spacing: 2px;
}

.subtitle {
  color: #aaaaaa;
  margin-bottom: 30px;
  font-size: 16px;
}

.features {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.feature {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 10px 16px;
  background: #000000;
  border: 1px solid #333;
  border-radius: 4px;
  font-size: 14px;
  color: #e0e0e0;
}

.icon {
  font-size: 18px;
  color: #00ff00;
  font-weight: bold;
}

.actions {
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.btn {
  display: block;
  padding: 14px 24px;
  border-radius: 4px;
  font-size: 16px;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.3s;
  border: none;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.btn-primary {
  background: #00ff00;
  color: #000000;
}

.btn-primary:hover {
  background: #00cc00;
  box-shadow: 0 0 15px rgba(0, 255, 0, 0.4);
}

.btn-secondary {
  background: transparent;
  color: #00ff00;
  border: 2px solid #00ff00;
}

.btn-secondary:hover {
  background: rgba(0, 255, 0, 0.1);
}
</style>
