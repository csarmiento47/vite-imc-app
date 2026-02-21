<template>
    <div>
        <h3 class="mb-3">Historial IMC</h3>

        <div v-if="registros.length">
            <TablaComponent :registros="registros" :nombre="nombre" @actualizar="cargarRegistros" />

            <ChartComponent :registros="registros" />
        </div>

        <div v-else class="alert alert-warning"> 
            No hay registros almacenados
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import TablaComponent from '../components/TablaComponent.vue'
import ChartComponent from '../components/ChartComponent.vue'

const registros = ref([])
const nombre = ref('')

const cargarRegistros = () => {
    registros.value = JSON.parse(localStorage.getItem('registros')) || []
}

const cargarNombre = () => {
    nombre.value = localStorage.getItem('nombre') || ''
}

onMounted(() => {
    cargarRegistros()
    cargarNombre()
})
</script>