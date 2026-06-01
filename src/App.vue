<script setup>
import { ref, onMounted } from "vue";
import PerfumeCard from "./components/PerfumeCard.vue";

const SHEET_ID = "18xq2K_cqYrnWCRg-ykzGqJjap4gLQjgjtndiy98Fi_8";
const perfumes = ref([]);
const loading = ref(true);
const erro = ref("");

const fetchPerfumeData = async () => {
  try {
    // Exporta a planilha como CSV usando o endpoint de exportação do Google
    const url = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/export?format=csv&gid=0`;
    
    const response = await fetch(url);
    
    if (!response.ok) {
      throw new Error(`Erro HTTP: ${response.status}`);
    }
    
    const text = await response.text();
    const lines = text.split('\n').filter(line => line.trim());
    
    if (lines.length < 2) {
      console.warn("Nenhum dado encontrado na planilha");
      return;
    }
    
    // Pula o cabeçalho (primeira linha)
    const data = lines.slice(1).map((line, index) => {
      // Separa valores por vírgula, tratando URLs que podem conter vírgulas
      const parts = line.split(',');
      return {
        id: index + 1,
        title: parts[0]?.trim() || "",
        description: parts[1]?.trim() || "",
        image: parts.slice(2).join(',').trim() || "", // Junta o resto em caso de URL com vírgulas
      };
    }).filter(item => item.title); // Remove linhas vazias
    
    perfumes.value = data;
    erro.value = "";
  } catch (error) {
    console.error("Erro ao buscar dados da planilha:", error);
    erro.value = `Erro: ${error.message}`;
  } finally {
    loading.value = false;
  }
};

onMounted(() => {
  fetchPerfumeData();
});
</script>

<template>
  <div class="container">
    <header class="header">
      <h1>Ladu Perfumaria</h1>
      <p class="subtitle">Catálogo de Fragrâncias</p>
    </header>

    <main class="catalog">
      <div v-if="loading" class="loading">
        <p>⏳ Carregando produtos...</p>
      </div>
      <div v-else-if="erro" class="error">
        <p>❌ {{ erro }}</p>
      </div>
      <div v-else-if="perfumes.length === 0" class="empty">
        <p>⚠️ Nenhum produto encontrado na planilha</p>
      </div>
      <PerfumeCard
        v-for="perfume in perfumes"
        v-else
        :key="perfume.id"
        :title="perfume.title"
        :description="perfume.description"
        :image="perfume.image"
      />
    </main>
  </div>
</template>

<style>
/* Global resets for the demo */
body {
  background-color: #fafafa;
  color: #333;
  margin: 0;
  font-family:
    "Inter",
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    Roboto,
    Oxygen,
    Ubuntu,
    Cantarell,
    "Open Sans",
    "Helvetica Neue",
    sans-serif;
}

#app {
  display: block;
  max-width: none;
  margin: 0;
  padding: 0;
}
</style>

<style scoped>
.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 4rem 2rem;
}

.header {
  text-align: center;
  margin-bottom: 4rem;
}

.header h1 {
  font-family: "Barlow", sans-serif;
  font-size: 2.8rem;
  font-weight: 900;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin: 0;
  color: var(--vt-c-purple);
}

.subtitle {
  font-family: "Cormorant Garamond", serif;
  color: var(--vt-c-gold);
  font-weight: 500;
  letter-spacing: 0.1em;
  font-style: italic;
  font-size: 1.2rem;
  margin-top: 0.5rem;
}

.catalog {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 2.5rem;
}

.loading,
.empty,
.error {
  grid-column: 1 / -1;
  text-align: center;
  padding: 2rem;
  color: #999;
  font-size: 1.1rem;
}

.error {
  color: #d32f2f;
  background-color: #ffebee;
  border-radius: 5px;
}

@media (max-width: 600px) {
  .catalog {
    grid-template-columns: 1fr;
  }
}
</style>
