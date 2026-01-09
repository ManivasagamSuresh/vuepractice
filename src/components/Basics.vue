<template>
    <div>
        <div v-html="channel"></div>
        <!--it will use only the data from script, and over write the content inside the tag -->

        <div v-text="channel"></div>
        <!-- will doispaly the exact html here -->

        <h2 v-bind:id="headingId">Heading2</h2>
        <!-- OR -->
        <h2 :id="headingId">Heading2</h2>
        <!-- OR -->
        <h2 id="headingIddd">Heading2</h2>
        <button :disabled="isDisabled">normal</button>
        <!-- short hand notation above for vbind -->
        <button v-bind:disabled="isDisabled">button</button>

        <!-- Both underline and danger class will apply here -->
        <h2 class="underline" :class="status">text with class</h2>

        <h2 class="underline" :class="isDisabled ? 'disabled' : 'notdisabled'">
            added class conditionally
        </h2>

        <h3 :class="[isPRomoted && 'promoted', isSoldOut ? 'SoldOut' : 'NotSoldOut']">
            conditional array class
        </h3>

        <h3 :class="{ promoted: isPRomoted, SssoldOut: isSoldOut }">conditional object class</h3>

        <div :style="{ color: 'red' }">inline style</div>
        <div :style="styleObject">inline style with object passed</div>

        <p>{{ count }}{{ name }}</p>
        <h1 @click="increment">Click to increace count</h1>
    </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
const name = 'mani'
const count = ref(0)
let headingId = 'heading'
let isDisabled = false
let channel = `<b>Bold text</b>`
let status = 'danger'
let isPRomoted = false
let isSoldOut = true
let styleObject = {
    color: 'green',
    'font-size': '40px',
}
function increment() {
    // .value is needed in JavaScript
    console.log(count.value)
    count.value++
}
</script>

<style scoped></style>