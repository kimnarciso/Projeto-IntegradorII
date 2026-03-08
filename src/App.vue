<script setup>
import AppHeader from './components/AppHeader.vue'
import HeaderFlower from './components/HeaderFlower.vue'
import AppCards from './components/AppCards.vue';
import AppRegistry from './components/AppRegistry.vue';
import AppGift from './components/AppGift.vue';
import AppFooter from './components/AppFooter.vue';
</script>

<template>
    <AppHeader/>
    <h1>Jenny & jason</h1>
    <HeaderFlower/>
    <AppCards/>
    <AppRegistry/>
    <div class="alianca">
    <img src="@/assets/alianca.png" alt="aliança">
    </div>
    <AppGift/>
    <AppFooter/>
</template>

<style scoped>
h1 {
  color: #000;
  font-size: 9rem;
  text-align: center;
  font-family: "Aboreto", system-ui;
  font-weight: lighter;
  margin: 10vw 10px 6vw;
}
.alianca {
  background-color: #D8C9B6;
  padding: 40px;
}
img {
  display: block;
  margin: 0px auto;
  max-width: 250px;
}

@media (max-width:1024px){
  h1 {
    font-size: 6rem;
  }
  img {
    max-width: 150px;
  }
}


@media (max-width:600px){
  h1 {
    font-size: 3rem;
    margin: 30vw 0 10px;
  }
  .alianca {
    padding: 20px;
  }
  img {
    max-width: 100px;
  }
}


</style>
