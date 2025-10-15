<template>
  <div class="card info-card">
    <h2>Bienvenido al Servicio Exprés</h2>
    <p>
      Este servicio permite la expedición del documento de <strong>Alineamiento y Número Oficial</strong> el mismo día de la solicitud. Está dirigido a fraccionamientos autorizados por la Dirección General de Desarrollo Urbano.
    </p>
          <a href="public\formatounico.pdf" download="Formato Único de Solicitud.pdf" class="boton-descarga">
          Formato Único de Solicitud
        </a>

    <div class="info-section">
      <h3>Requisitos</h3>
      <div class="requisitos-columns">
        <div class="requisito-card">
          <h4>A. Alineamiento y Asignación de Número Oficial</h4>
          <ul>
            <li>Original del formato único de solicitud.</li>
            <li>Copia simple de la escritura pública inscrita.</li>
            <li>Copia de la identificación oficial del propietario.</li>
            <li>Si aplica, carta poder o representación legal.</li>
            <li>Si es persona moral, acta constitutiva y representación legal.</li>
          </ul>
        </div>
        <div class="requisito-card">
          <h4>B. Número Oficial</h4>
          <ul>
            <li>Original del formato único de solicitud.</li>
            <li>Copia simple de la escritura pública inscrita.</li>
            <li>Copia de la identificación oficial del propietario.</li>
            <li>Si aplica, carta poder o representación legal.</li>
            <li>Si es persona moral, acta constitutiva y representación legal.</li>
          </ul>
        </div>
      </div>
      <p class="nota">
      <strong>Nota:</strong> Máximo cinco trámites por solicitante.
      </p>
    </div>
    

    <div class="info-section">
      <h3>Pasos para la Gestión del Trámite</h3>
      <ol>
        <li>Acudir al módulo de la delegación correspondiente a tu colonia.</li>
        <li>Entregar los requisitos completos para validación del asesor.</li>
        <li>Recibir el recibo de pago y liquidarlo en cajas de Tesorería.</li>
        <li>Confirmado el pago, el documento final se enviará al correo electrónico que proporcionaste.</li>
      </ol>
    </div>

    <button @click="emit('navigate')">
      Iniciar Validación de Colonia
    </button>
  </div>
</template>

<script setup>
const emit = defineEmits(['navigate']);
</script>