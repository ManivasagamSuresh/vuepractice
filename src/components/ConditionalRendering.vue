<script setup lang="ts">
  interface Props {
  count: number
  title?: string
}
import { ref } from 'vue'
defineProps<Props>()  
// --> this is to define the typescript definition also the props

</script>

<template>
  <div v-if="count === 0">
  Hello Im conditional render component 0
  </div>
  <div v-else-if="count === 2">
  Hello Im conditional render component 2
  </div>
  <!-- below v else should be placed next to the v-if or it wont wokr-->
  <div v-else>not zero normal component</div>


  <template v-if="count === 0">
    <div>hello this is like react fragments</div>
    <div>to wrap multiple elements. empty node usage in react</div>
  </template>

  <div v-show="count">using v-show, like a boolean</div> 
  <!-- difference is , if false => then v-show will be in dom with display none style, but v-if  will be removed from dom itself -->
</template>

<style scoped>

</style>
