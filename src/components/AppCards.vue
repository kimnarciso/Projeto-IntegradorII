<script setup>
import { onMounted } from "vue"

onMounted(() => {
    const cards = document.querySelectorAll(".card")

    const observer = new IntersectionObserver((entries) => {
        entries.forEach((entry) => {
            if (entry.isIntersecting) {
                entry.target.classList.add("aparecer")
            }
        })
    })

    cards.forEach((card) => observer.observe(card))
})
</script>

<template>
    <div class="conteiner">
        <ul>
            <li>
                <a href="#" class="story card">OUR STORY</a>
            </li>
            <li>
                <a href="#" class="details card">THE DETAILS</a>
            </li>
            <li>
                <a href="#" class="church card">RSVP</a>
            </li>
            <li>
                <a href="#" class="cartao card">REGISTRY</a>
            </li>
        </ul>
    </div>
</template>

<style scoped>
.conteiner {
    margin: 6vw 10vw;
    z-index: 1;
}

.conteiner ul {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-around;
    gap: 40px 0px;
}

.story {
    background-image: url('@/assets/story.png');
    background-size: cover;
    background-position: center;
    height: 80vh;
    width: 35vw;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 12px;
    color: #FFFFFF;
    font-size: 1.6rem;
    text-decoration: underline;
    font-family: "Cormorant Garamond", serif;
}

.details {
    background-image: url('@/assets/decoracao.png');
    background-size: cover;
    background-position: center;
    height: 80vh;
    width: 35vw;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 20px;
    color: #FFFFFF;
    font-size: 1.6rem;
    text-decoration: underline;
    font-family: "Cormorant Garamond", serif;
}

.church {
    background-image: url('@/assets/igreja.png');
    background-size: cover;
    background-position: center;
    height: 80vh;
    width: 35vw;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 12px;
    color: #FFFFFF;
    font-size: 1.6rem;
    text-decoration: underline;
    font-family: "Cormorant Garamond", serif;
}

.cartao {
    background-image: url('@/assets/cartao_de_registro.png');
    background-size: cover;
    background-position: center;
    height: 80vh;
    width: 35vw;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 12px;
    color: #FFFFFF;
    font-size: 1.6rem;
    text-decoration: underline;
    font-family: "Cormorant Garamond", serif;
}

.card {
    opacity: 0;
    transform: translateY(60px);
    transition: all 0.8s ease;
}

.card.aparecer {
    opacity: 1;
    transform: translateY(0);
}

.story.aparecer {
    transition-delay: 0.2s;
}

.details.aparecer {
    transition-delay: 0.4s;
}

.church.aparecer {
    transition-delay: 0.6s;
}

.cartao.aparecer {
    transition-delay: 0.8s;
}

@media (max-width:1024px) {
    .conteiner {
        margin: 5vh 3vw;
    }

    .conteiner ul {
        display: block;
    }

    .conteiner ul li {
        padding: 15px 0;
    }

    .story {
        height: 60vh;
        width: 90vw;
        font-size: 2.5rem;
        margin: 0 auto;
        background-position: center bottom;
    }

    .details {
        height: 60vh;
        width: 93vw;
        font-size: 2.5rem;
        margin: 0 auto;
    }

    .church {
        height: 60vh;
        width: 90vw;
        font-size: 2.5rem;
        margin: 0 auto;
    }

    .cartao {
        height: 60vh;
        width: 90vw;
        font-size: 2.5rem;
        margin: 0 auto;
    }
}


@media (max-width:600px) {
    .story {
        height: 50vh;
        font-size: 1.5rem;
    }

    .details {
        height: 50vh;
        font-size: 1.5rem;
    }

    .church {
        height: 50vh;
        font-size: 1.5rem;
    }

    .cartao {
        height: 50vh;
        font-size: 1.5rem;
    }
}
</style>