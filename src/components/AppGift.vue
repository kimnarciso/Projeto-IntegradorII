<script setup>

</script>

<template>
    <div class="gift">
        <h2>GIFT REGISTRY</h2>
        <p>
            Your love and presence mean everything to us. For those who wish to bless our new beginning with a gift, we’ve thoughtfully selected a few meaningful options. Each contribution, no matter the size, will be part of the memories we build together.
        </p>
        <a href="#">VIEW GIFT LIST</a>
    </div>
</template>

<style scoped>
.gift {
    background-image: url('@/assets/img_gift.png');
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
.gift h2 {
    font-size: 2rem;
    font-weight: normal;
    text-align: center;
    opacity: 0.8;
}
.gift p {
    font-size: 1.8rem;
    max-width: 680px;
    text-align: center;
    font-family: "Cormorant Garamond", serif;
}
.gift a {
    background-color: #7D7662;
    padding: 10px 10vw;
    border-radius: 30px;
}
.gift a:hover {
    background-color: #a99f85;
    transition: 0.3s ease-in-out;
}

@media (max-width:1024px){
  .gift {
    height: 50vh;
  }
}


@media (max-width:600px){
  .gift {
    height: 40vh;
    gap: 20px;
  }
  .gift h2 {
    font-size: 1.5rem;
  }
  .gift p {
    font-size: 1rem;
    max-width: 350px;
  }
  .gift a {
    font-size: 0.6rem;
  }
}
</style>