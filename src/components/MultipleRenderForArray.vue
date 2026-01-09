<script setup lang="ts">
let name = ['mani', 'bakya', 'mb']
let fullNames = [
    { name: 'mani', age: 27 },
    { name: 'bakya', age: 26 },
    { name: 'mb', age: 13 },
]
let fullNamesObj = { name: 'mani', age: 27 }

</script>

<template>



    <div v-for="value in name">{{ value }}</div>
    <div v-for="(value, index) in name" :key="index">{{ value }}</div>
    <div v-for="(value, index) in fullNames" :key="index">{{ value.name }}{{ value.age }}</div>
    <div v-for="(value, key, index) in fullNamesObj" :key="key">{{ key }}{{ value }}{{ index }}</div>
    <!-- second values are keys in object and index is index value for above last one  -->




    <!-- to use multiple elements -->
    <template v-for="value in name">
        <div>{{ value }}</div>
        <hr />
    </template>




    <!-- we cannot mix v-if with v-for, because vue first calculate v-if before v-for, so error. v-if has more -->
    <template>
        <!-- <h2 v-for="value in name" :key="value" v-if="value === 'mb'"> {{ value }}</h2> -->
    </template>



    <!-- instead use as below. -->
    <template v-for="value in name" :key="value">
        <h2 v-if="value === 'mb'"> {{ value }}</h2>
    </template>


</template>

<style scoped></style>
