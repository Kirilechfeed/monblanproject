<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import Header from "./components/header.vue";
import ItemList from "./components/ItemList.vue";

const mode = ref("list");
const isMobile = ref(window.innerWidth < 769);

const updateMode = () => {
  const mobile = window.innerWidth < 769;
  isMobile.value = mobile;
  if (mobile) {
    mode.value = "grid";
  }
};

onMounted(() => {
  updateMode();
  window.addEventListener("resize", updateMode);
});

onUnmounted(() => {
  window.removeEventListener("resize", updateMode);
});
</script>

<template>
  <main class="main">
    <img
      class="main__image-left"
      src="../src/assets/img/Vector 1.svg"
      alt="main"
    />
    <img
      class="main__image-right"
      src="../src/assets/img/bg-2.svg"
      alt="main"
    />
    <div class="main__content">
      <Header />

      <div v-if="!isMobile" class="controls">
        <button @click="mode = 'grid'" :class="{ active: mode === 'grid' }">
          <img
            :src="`../src/assets/img/${mode === 'grid' ? 'grid_active.svg' : 'grid.svg'}`"
            alt="grid"
          />
        </button>

        <button @click="mode = 'list'" :class="{ active: mode === 'list' }">
          <img
            :src="`../src/assets/img/${mode === 'list' ? 'list_active.svg' : 'list.svg'}`"
            alt="list"
          />
        </button>
      </div>
      <div class="item-list-container">
        <ItemList :view="mode" />
      </div>
    </div>
  </main>
</template>

<style scoped>
.main {
  height: 100%;
  position: relative;
  background-color: #fafafa;
}
.main__image-left {
  position: absolute;
  left: 0;
  top: 0;
}
.main__image-right {
  position: absolute;
  right: 0;
  bottom: 0;
}
.main__content {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.controls {
  margin: 16px 0;
  display: flex;
  gap: 4px;
  justify-content: end;
  max-width: 1000px;
  margin: 0 auto;
  width: 100%;
}

.controls button {
  background: #fff;
  cursor: pointer;
}
.controls button.active {
  color: #fff;
}
.item-list-container {
  width: 100%;
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 8px;
}

@media (max-width: 768px) {
  .main__content {
    padding: 0 16px;
    gap: 16px;
  }

  .controls {
    justify-content: center;
    max-width: 100%;
    padding: 0 8px;
  }

  .controls button {
    width: 48px;
    height: 48px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .item-list-container {
    max-width: 100%;
    padding: 0 8px;
  }
}

@media (max-width: 560px) {
  .main__content {
    padding: 0 12px;
  }

  .controls {
    gap: 8px;
  }
}
</style>
