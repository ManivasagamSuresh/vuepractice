<template>
    <div>
        <h2>{{ 2+3+5 }}</h2>
        <h2>{{ add(3,5) }}</h2>
    </div>
</template>

<script setup lang="ts">
    let numA = 7
const add = (a:number, b:number)=>{
    return a+b+numA
}
</script>

<style scoped>

</style> 