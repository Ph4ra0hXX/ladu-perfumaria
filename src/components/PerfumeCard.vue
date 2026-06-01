<script setup>
defineProps({
  title: String,
  description: String,
  image: String,
});
</script>

<template>
  <div class="perfume-card">
    <div class="image-container">
      <img :src="image" :alt="title" />
    </div>
    <div class="info">
      <h3>{{ title }}</h3>
      <p>{{ description }}</p>
    </div>
  </div>
</template>

<style scoped>
.perfume-card {
  display: flex;
  flex-direction: column;
  background: #fff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow:
    0 10px 20px rgba(0, 0, 0, 0.05),
    0 4px 6px rgba(0, 0, 0, 0.02);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  border: 1px solid rgba(0, 0, 0, 0.03);
}

.perfume-card:hover {
  transform: translateY(-10px) scale(1.02);
  box-shadow:
    0 20px 30px rgba(0, 0, 0, 0.1),
    0 10px 15px rgba(99, 69, 140, 0.1);
}

.image-container {
  width: 100%;
  aspect-ratio: 1/1;
  overflow: hidden;
  background-color: #f9f9f9;
}

.image-container img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.info {
  padding: 1.5rem;
  text-align: center;
}

.info h3 {
  margin: 0 0 0.5rem 0;
  font-family: "Barlow", sans-serif;
  font-weight: 900;
  color: var(--vt-c-purple);
  font-size: 1.2rem;
  text-transform: uppercase;
}

.info p {
  margin: 0;
  font-family: "Cormorant Garamond", serif;
  color: #000;
  font-size: 1rem;
  font-weight: 600;
}
</style>
