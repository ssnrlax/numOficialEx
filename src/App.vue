<template>
  <div id="app-wrapper">
    <header class="app-header">
      <div class="logo">
        <img src="/img/Logo Ayuntamiento de León 2024-2027 Blanco.png" alt="Logo Ayuntamiento de León" class="leonLogo" />
      </div>
      <h2 class="servicio">Servicio Exprés: Número Oficial</h2>
    </header>

    <main class="container">
      <LandingPage v-if="currentPage === 'landing'" @navigate="currentPage = 'form'" />
      <ValidationForm v-else />
    </main>

    <footer class="app-footer">
      <p><strong>Dirección General de Desarrollo Urbano</strong></p>
      <p>Blvd. J.J. Torres Landa 1701, Edificio A, Col. El Tlacuache, C.P. 37500, León, Gto.</p>
      <p>Tel. (477) 146 7200 | du.leon.gob.mx</p>
    </footer>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import LandingPage from './components/LandingPage.vue';
import ValidationForm from './components/ValidationForm.vue';

const currentPage = ref('landing');
</script>