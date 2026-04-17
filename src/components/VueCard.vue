<script setup>
import axios from 'axios';
import { ref } from 'vue';

const data = ref([]);
let page = 0;

async function getImg() {
    try {
        const baseURL = 'https://picsum.photos/v2/list';
        page += 1;
        const limit = 3;
        const url = `${baseURL}?page=${page}&limit=${limit}`

        const res = await axios.get(url);
        data.value.push(...res.data);
        
    } catch(error) {
        console.log(error);
    }
}

function resetImg() {
    data.value = [];
}
</script>

<template>
    <h1>이미지</h1>
    <button @click="getImg">다음</button> 
    <button @click="resetImg">리셋</button>

    <div class="container">
        <div class="card" v-for="value in data">
            <div class="card-img" :style="{backgroundImage: `url('${value.download_url}')`}"></div>
            <div class="card-text">{{ value.id }} : {{ value.author }}</div>
        </div>
    </div>
</template>

<style>
.container {
    padding: 20px;
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 20px;
}

.card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 10px;
}

.card-img {
    padding-top: 60%;
    background-position: center;
    background-size: cover;
    background-repeat: no-repeat;
}
</style>