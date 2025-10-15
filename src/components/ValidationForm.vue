<template>
  <div class="card">
    <h2>Consulta de Módulo de Atención</h2>
    <p>Escribe el nombre de tu colonia para identificar el módulo correspondiente.</p>
    <form @submit.prevent="handleSubmit">
      <label for="colonia-autocomplete">Colonia:</label>
      <AutoComplete
        id="colonia-autocomplete"
        v-model="selectedColoniaText"
        :suggestions="filteredColonias"
        @complete="searchColonia"
        placeholder="Comienza a escribir para buscar..."
      /> <button type="submit">Consultar Módulo</button>
    </form>

    <div v-if="result" :class="['result-card', result.status]">
      <div v-if="result.status === 'success'">
        <h3>¡Colonia dentro del Programa!</h3>
        <p>El lugar para el ingreso del trámite es:</p>
        <div class="info-box">
          <p><strong>Módulo de atención:</strong> {{ result.data.nombreModulo }}</p>
          <p><strong>Dirección:</strong> {{ result.data.direccionModulo }}</p>
          <p><strong>Horario de ingreso:</strong> Lunes a Viernes de 8:00 a 14:00 horas.</p>
        </div>
        <p class="nota">Recuerda llevar todos los requisitos mencionados en la página anterior.</p>
      </div>
      <div v-if="result.status === 'error'">
        <h3>Colonia no encontrada</h3>
        <p>La colonia '{{ result.searchedText }}' no se encuentra en la lista de fraccionamientos autorizados para el servicio exprés.</p>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue';
import AutoComplete from 'primevue/autocomplete';
import { modulosInfo } from '../modulosData.js';

const selectedColoniaText = ref('');
const allColonias = ref([]);
const filteredColonias = ref([]); 
const result = ref(null);

onMounted(async () => {
  try {
    const response = await fetch('http://localhost/numoficialex/consultaColonias.php');
    const responseData = await response.json();
    if (responseData && responseData.success && Array.isArray(responseData.data)) {
      allColonias.value = responseData.data;
    } else {
      console.error('Error: La respuesta de la API no tiene un formato reconocible.', responseData);
    }
  } catch (error) {
    console.error('Error de conexión con la API:', error);
  }
});

const searchColonia = (event) => {
  const query = event.query.toLowerCase();
  if (!query.trim()) {
    filteredColonias.value = [];
    return;
  }

  const resultados = allColonias.value.filter(colonia => {
    return colonia.fraccionamiento.toLowerCase().includes(query);
  });
  filteredColonias.value = resultados.map(colonia => colonia.fraccionamiento);
};

const handleSubmit = () => {
  const inputText = selectedColoniaText.value.trim();
  
  if (!inputText) {
    result.value = null;
    return;
  }

  const isValid = allColonias.value.find(
    colonia => colonia.fraccionamiento.toLowerCase() === inputText.toLowerCase()
  );

  if (isValid && isValid.delegacion) {
    const infoModulo = modulosInfo[isValid.delegacion];
    result.value = { 
      status: 'success', 
      data: { 
        nombreModulo: isValid.delegacion,
        direccionModulo: infoModulo ? infoModulo.direccion : "Dirección no encontrada."
      } 
    };
  } else {
    result.value = { 
      status: 'error',
      searchedText: inputText
    };
  }
};
</script>

<style scoped>
  .p-autocomplete {
    width: 100%;
  }
</style>