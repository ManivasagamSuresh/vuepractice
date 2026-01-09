<template>
    <div>
        {{ count }} {{ name }}
        <!-- <h1 v-on:click="increment">Click to increace count</h1> -->
        <h1 @click="increment(1, $event)">Click to increace count</h1>
        <h1 @click="decrement(1, $event)">Click to decreace count</h1>


        <!-- add multiple functions in one event using comma -->
        <h1 @click="handleCHange($event),increment(1, $event)">Click to increace count</h1>


        <h1 v-on:mouseover="count = count+1">mouseover to increace count</h1>
       
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const count = ref(0)
const name = ref('mani');

function handleCHange(e: Event){
    console.log(e);
    name.value = 'mb'
}
function increment(num: number, event:Event) {

    // .value is needed in JavaScript
    // console.log(count.value)
    count.value += num;
    console.log(event);
}
function decrement(num: number, event:Event) {

    // .value is needed in JavaScript
    // console.log(count.value)
    count.value -= num;
    console.log(event);
}
</script>

<style scoped></style>