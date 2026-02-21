<template>
    <div class="card shadow-lg mt-4">
        <div class="card-header">
            <h5 class="card-title">Evoluación IMC / tiempo</h5>
        </div>
        <div class="card-body">
            <canvas ref="canvas"></canvas>
        </div>
    </div>
</template>


<script setup>
import { ref, onMounted, watch } from 'vue'
import Chart from 'chart.js/auto'

const props = defineProps(['registros'])
const canvas = ref(null)
let chart = null

const obtenerColor = () => {
    if (!props.registros.length) return 'gray';

    const ultimo = props.registros[props.registros.length - 1].estado

    if (ultimo === 'Bajo peso') return 'blue'
    if (ultimo === 'Peso normal') return 'green'
    if (ultimo === 'Sobrepeso') return 'orange'
    return 'red'
}


const crearGrafico = () => {
    if (!canvas.value) return
    if (chart) {
        chart.destroy()
        chart = null
    }

    chart = new Chart(canvas.value, {
        type: 'line',
        data: {
            labels: props.registros.map(r => r.fecha),
            datasets: [{
                label: 'IMC',
                data: props.registros.map(r => r.imc),
                fill: false,
                pointStyle: 'circle',
                pointRadius: 10,
                pointHoverRadius: 15,
                borderColor: obtenerColor(),
                tension: 0.3
            }]
        },
        options: {
            plugins: {
                legend: {
                    display: false,
                },
                title: {
                    display: true,
                    text: 'Evolución IMC en el tiempo',
                }
            },
            responsive: true,
        },
    })
}


onMounted(() => {
    if (props.registros.length) {
        crearGrafico()
    }
})

watch(
    () => props.registros,
    () => crearGrafico(),
    { deep: true }
)

</script>