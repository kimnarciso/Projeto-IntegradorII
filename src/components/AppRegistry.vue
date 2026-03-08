<script setup>

</script>

<template>
    <div class="registry">
        <h2>REGISTRY</h2>
        <p>
            Your presence is the most cherished gift. Should you wish to contribute, we've created a honeymoon registry
            to help us embark on a memorable adventure to the Amalfi Coast.
        </p>
        <a href="#">GO TO REGISTRY</a>
    </div>
</template>

<style scoped>
.registry {
    background-image: url('@/assets/flower.png');
    background-size: cover;
    background-position: center;
    height: 90vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    box-shadow: 0 2px 4px rgba(38, 24, 27, 0.5);
    font-family: "Open Sans", sans-serif;
    color: #FFFFFF;
    gap: 40px;
}
.registry h2 {
    font-size: 2rem;
    font-weight: normal;
    text-align: center;
    opacity: 0.8;
}
.registry p {
    font-size: 1.8rem;
    max-width: 680px;
    text-align: center;
    font-family: "Cormorant Garamond", serif;
}
.registry a {
    background-color: #7D7662;
    padding: 10px 10vw;
    border-radius: 30px;
}
.registry a:hover {
    background-color: #a99f85;
    transition: 0.3s ease-in-out;
}

@media (max-width:1024px){
  .registry {
    height: 50vh;
  }
}


@media (max-width:600px){
  .registry {
    height: 40vh;
    gap: 20px;
  }
  .registry h2 {
    font-size: 1.5rem;
  }
  .registry p {
    font-size: 1rem;
    max-width: 350px;
  }
  .registry a {
    font-size: 0.6rem;
  }
}
</style>