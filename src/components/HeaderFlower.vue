<script setup>

</script>

<template>
    <div class="banner">
        <p>With love and gratitude, we invite you to share in the joy of our wedding day.<br><br>
            Saturday, September <span>20, 2025</span> The Golden Elm Manor, St. Augustine, New York</p>
    </div>
</template>

<style scoped>
.banner {
    background-image: url('@/assets/flowers.png');
    background-size: cover;
    background-position: center;
    height: 80vh;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: 0 2px 4px rgba(38, 24, 27, 0.5);
}

.banner p {
    color: #FFFFFF;
    font-family: "Cormorant Garamond", serif;
    font-size: 1.8rem;
    max-width: 470px;
    text-align: center;
}

.banner p span {
    font-family: "Cormorant Infant", serif;
}

@media (max-width:1024px){
  .banner {
    height: 40vh;
  }
}


@media (max-width:600px){
  .banner {
    height: 30vh;
  }
  .banner p {
    font-size: 1rem;
    max-width: 270px;
  }
}
</style>