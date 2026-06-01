<script setup>
import { ref, onMounted, computed } from "vue";
import PerfumeCard from "./components/PerfumeCard.vue";

const SHEET_ID = "18xq2K_cqYrnWCRg-ykzGqJjap4gLQjgjtndiy98Fi_8";
const perfumes = ref([]);
const loading = ref(true);
const erro = ref("");
const searchQuery = ref("");

const perfumesFiltrados = computed(() => {
  if (!searchQuery.value.trim()) {
    return perfumes.value;
  }
  const query = searchQuery.value.toLowerCase();
  return perfumes.value.filter(
    (perfume) =>
      perfume.title.toLowerCase().includes(query) ||
      perfume.description.toLowerCase().includes(query),
  );
});

const fetchPerfumeData = async () => {
  try {
    // Exporta a planilha como CSV usando o endpoint de exportação do Google
    const url = `https://docs.google.com/spreadsheets/d/${SHEET_ID}/export?format=csv&gid=0`;

    const response = await fetch(url);

    if (!response.ok) {
      throw new Error(`Erro HTTP: ${response.status}`);
    }

    const text = await response.text();
    const lines = text.split("\n").filter((line) => line.trim());

    if (lines.length < 2) {
      console.warn("Nenhum dado encontrado na planilha");
      return;
    }

    // Pula o cabeçalho (primeira linha)
    const data = lines
      .slice(1)
      .map((line, index) => {
        // Separa valores por vírgula, tratando URLs que podem conter vírgulas
        const parts = line.split(",");
        return {
          id: index + 1,
          title: parts[0]?.trim() || "",
          description: parts[1]?.trim() || "",
          image: parts.slice(2).join(",").trim() || "", // Junta o resto em caso de URL com vírgulas
        };
      })
      .filter((item) => item.title); // Remove linhas vazias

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
      <img src="/logo.png" alt="Logo Ladu Perfumaria" class="logo" />
      <h1>Ladu Perfumaria</h1>
    </header>

    <div class="search-container">
      <div class="search-wrapper">
        <input
          v-model="searchQuery"
          type="text"
          placeholder="Buscar por nome ou descrição..."
          class="search-input"
        />
        <button
          v-if="searchQuery"
          @click="searchQuery = ''"
          class="clear-btn"
          title="Limpar busca"
        >
          ✕
        </button>
        <span class="search-icon">🔍</span>
      </div>
      <div v-if="searchQuery" class="search-results-count">
        {{ perfumesFiltrados.length }} resultado{{
          perfumesFiltrados.length !== 1 ? "s" : ""
        }}
      </div>
    </div>

    <main class="catalog">
      <div v-if="loading" class="loading">
        <p>⏳ Carregando produtos...</p>
      </div>
      <div v-else-if="erro" class="error">
        <p>❌ {{ erro }}</p>
      </div>
      <div v-else-if="perfumesFiltrados.length === 0" class="empty">
        <p>⚠️ Nenhum perfume encontrado</p>
      </div>
      <PerfumeCard
        v-for="perfume in perfumesFiltrados"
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

.logo {
  max-width: 120px;
  height: auto;
  margin-bottom: 1.5rem;
}

.header h1 {
  font-family: "Cinzel", serif;
  font-size: 2rem;
  font-weight: 400;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  margin: 0;
  color: var(--vt-c-purple);
}

.search-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 3rem;
  gap: 0.75rem;
}

.search-wrapper {
  width: 100%;
  max-width: 500px;
  position: relative;
  display: flex;
  align-items: center;
}

.search-input {
  width: 100%;
  padding: 1rem 4.5rem 1rem 1.25rem;
  font-size: 1rem;
  border: 2px solid #e0d5c7;
  border-radius: 50px;
  background: linear-gradient(135deg, #ffffff 0%, #faf9f7 100%);
  color: #333;
  transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  font-family: "Inter", sans-serif;
  font-weight: 500;
  letter-spacing: 0.3px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.search-input::placeholder {
  color: #b8a89a;
  font-weight: 400;
}

.search-input:hover {
  border-color: var(--vt-c-gold);
  box-shadow: 0 4px 16px rgba(217, 169, 82, 0.15);
  background: linear-gradient(135deg, #ffffff 0%, #fffbf7 100%);
}

.search-input:focus {
  outline: none;
  border-color: var(--vt-c-purple);
  box-shadow:
    0 0 0 3px rgba(99, 69, 140, 0.1),
    0 8px 24px rgba(217, 169, 82, 0.2);
  background: #ffffff;
}

.search-input:focus::placeholder {
  color: transparent;
}

.search-icon {
  position: absolute;
  right: 1.25rem;
  pointer-events: none;
  font-size: 1.2rem;
  opacity: 0.6;
  transition: opacity 0.3s ease;
}

.input:focus ~ .search-icon {
  opacity: 1;
}

.clear-btn {
  position: absolute;
  right: 3.5rem;
  background: none;
  border: none;
  font-size: 1.2rem;
  color: #b8a89a;
  cursor: pointer;
  padding: 0;
  width: 24px;
  height: 24px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s ease;
  opacity: 0.7;
}

.clear-btn:hover {
  color: var(--vt-c-purple);
  opacity: 1;
  transform: scale(1.2);
}

.search-results-count {
  font-size: 0.85rem;
  color: var(--vt-c-gold);
  font-weight: 600;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(-5px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.subtitle {
  font-family: "Cormorant Garamond", serif;
  color: var(--vt-c-gold);
  font-weight: 500;
  letter-spacing: 0.1em;
  font-style: italic;
  font-size: 1.8rem;
  margin-top: 0.5rem;
}

.catalog {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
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
