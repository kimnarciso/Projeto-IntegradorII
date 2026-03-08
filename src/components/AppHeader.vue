<script setup>
import { ref } from "vue"

const menuOpen = ref(false)

function toggleMenu() {
  menuOpen.value = !menuOpen.value
}
</script>

<template>
  <nav>
    <div class="header">
      <div>
        <a href="#">J&J</a>
        <p>June 23rd, 2025</p>
      </div>
      <button class="hamburger" @click="toggleMenu">
        ☰
      </button>

      <ul :class="{ open: menuOpen }">
        <li><a href="#">HOME</a></li>
        <li><a href="#">OUR STORY</a></li>
        <li><a href="#">DETAILS</a></li>
        <li><a href="#">RSVP</a></li>
      </ul>
    </div>
  </nav>
</template>

<style scoped>
.header {
  background-color: #696766;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 25px;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  box-sizing: border-box;
  z-index: 4;
}

.header div {
  display: flex;
  gap: 10px;
  align-items: center;
}

.header div a {
  text-decoration: none;
  color: #FFFFFF;
  font-family: "Aboreto", system-ui;
  font-size: 25px;
}

.header div p {
  font-family: "Cormorant Garamond", serif;
  color: #FFFFFF;
  font-size: 14px;
}

.header ul {
  list-style: none;
  display: flex;
  gap: 30px;
  color: #FFFFFF;
}

.header ul li a {
  color: #FFFFFF;
  font-family: "Open Sans", sans-serif;
  font-size: 14px;
  text-decoration: none;
  position: relative;
}

.header ul li a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0px;
  width: 100%;
  height: 1px;
  background: #FFFFFF;
  transition: width 0.3s ease;
}

.header ul li a:hover::after {
  width: 0;
}

.hamburger {
  display: none;
  font-size: 24px;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
}

@media (max-width: 600px) {

  .hamburger {
    display: block;
  }

  .header ul {
    position: absolute;
    top: 70px;
    right: 0;
    background: #696766;
    flex-direction: column;
    width: 200px;
    padding: 20px;
    gap: 20px;

    display: none;
  }

  .header ul.open {
    display: flex;
  }

}
</style>