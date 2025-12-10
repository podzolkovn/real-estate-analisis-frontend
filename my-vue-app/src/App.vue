<template>
  <div
    style="
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background: #f0f0f0;
      min-width: 100vh;
      padding: 20px;
    "
  >
    <div
      style="
        width: 95%;
        max-width: 2200px;
        background: #ffffff;
        padding: 40px;
        border-radius: 12px;
        box-shadow: 0 6px 25px rgba(0,0,0,0.15);
      "
    >
      <h1 style="text-align: center; margin-bottom: 30px; color: #000;">
        Прогноз цен по городам
      </h1>

      <div style="margin-bottom: 25px; text-align: center;">
        <label style="font-weight: bold; margin-right: 10px; color: #000;">
          Выберите город:
        </label>
        <select v-model="selectedCity" style="padding: 8px 12px; font-size: 16px;">
          <option v-for="c in cities" :key="c" :value="c">{{ c }}</option>
        </select>
      </div>

      <div v-if="chartData" style="width: 100%; height: 700px;">
        <Line :data="chartData" :options="chartOptions" />
      </div>

      <p v-else style="text-align:center; font-size:16px; color:#000;">
        Загрузка данных...
      </p>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from "vue";
import axios from "axios";

import { Line } from "vue-chartjs";
import {
  Chart as ChartJS,
  LineElement,
  PointElement,
  CategoryScale,
  LinearScale,
  Tooltip,
  Legend,
  Title,
} from "chart.js";
import { ENDPOINTS } from "./config/api.js";

ChartJS.register(LineElement, PointElement, CategoryScale, LinearScale, Tooltip, Legend, Title);

const cities = ref([]);
const selectedCity = ref(null);
const chartData = ref(null);
const allData = ref(null);

onMounted(async () => {
  try {
    const response = await axios.get(ENDPOINTS.TEST, {
      headers: { "ngrok-skip-browser-warning": "true" },
    });

    allData.value = response.data;
    cities.value = Object.keys(allData.value);
    selectedCity.value = cities.value[0];
    buildChart(allData.value[selectedCity.value]);
  } catch (err) {
    console.error("Ошибка загрузки данных:", err);
  }
});

watch(selectedCity, () => {
  if (!allData.value || !selectedCity.value) return;

  const cityData = allData.value[selectedCity.value];
  if (!cityData) return;

  buildChart(cityData);
});

function buildChart(cityData) {
  chartData.value = {
    labels: cityData.map(item => item.ds.split("T")[0]),
    datasets: [
      {
        label: "Прогноз (yhat)",
        data: cityData.map(item => item.yhat),
        borderColor: "#1976d2",
        backgroundColor: "rgba(25, 118, 210, 0.2)",
        tension: 0.3,
        pointRadius: 4,
        pointBackgroundColor: "#1976d2",
        borderWidth: 3,
        fill: true,
      },
      {
        label: "Нижняя граница",
        data: cityData.map(item => item.yhat_lower),
        borderColor: "#ff9800",
        borderDash: [5, 5],
        borderWidth: 2,
        pointRadius: 0,
      },
      {
        label: "Верхняя граница",
        data: cityData.map(item => item.yhat_upper),
        borderColor: "#f44336",
        borderDash: [5, 5],
        borderWidth: 2,
        pointRadius: 0,
      },
    ],
  };
}

const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  plugins: {
    legend: {
      position: "top",
      labels: {
        color: "#000",
        font: { size: 14, weight: "bold" },
      },
    },
    title: {
      display: true,
      text: "Прогноз цен по выбранному городу",
      color: "#000",
      font: { size: 22, weight: "bold" },
    },
    tooltip: { mode: "index", intersect: false },
  },
  scales: {
    x: { ticks: { color: "#000", font: { size: 14 } }, grid: { color: "#eee" } },
    y: { ticks: { color: "#000", font: { size: 14 } }, grid: { color: "#eee" } },
  },
};
</script>
