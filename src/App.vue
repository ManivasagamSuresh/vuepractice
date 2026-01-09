<script setup lang="ts">

import Basics from './components/Basics.vue';
import ConditionalRendering from './components/ConditionalRendering.vue'
import Eventhandle from './components/Eventhandle.vue';
import Formhandle from './components/Formhandle.vue';
import Methods from './components/Methods.vue';
import MultipleRenderForArray from './components/MultipleRenderForArray.vue'



</script>

<template>
  <div>
    
    <!-- basics -->
    <!-- <Basics/> -->


    <!-- conditional -->
    <!-- <ConditionalRendering :count="count"/> -->

    <!-- render multiple cards like map -->
    <!-- <MultipleRenderForArray/> -->


    <!-- methods in vue -->
     <!-- <Methods/> -->


     <!-- event handling -->
      <!-- <Eventhandle/> -->


      <!-- form handling -->
       <Formhandle/>
  </div>
</template>

<style scoped>
.underline {
  text-decoration: underline;
}
</style>
