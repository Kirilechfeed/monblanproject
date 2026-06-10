<script setup>
import { onMounted, onUnmounted, ref } from "vue";
import Header from "./components/header.vue";
import ItemList from "./components/ItemList.vue";
import VectorLeft from "@/assets/img/Vector 1.svg";
import VectorRight from "@/assets/img/bg-2.svg";
import GridIcon from "@/assets/img/grid.svg";
import GridIconActive from "@/assets/img/grid_active.svg";
import ListIcon from "@/assets/img/list.svg";
import ListIconActive from "@/assets/img/list_active.svg";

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
    <img class="main__image-left" :src="VectorLeft" alt="main" />
    <img class="main__image-right" :src="VectorRight" alt="main" />
    <div class="main__content">
      <Header />

      <div v-if="!isMobile" class="controls">
        <button @click="mode = 'grid'" :class="{ active: mode === 'grid' }">
          <img :src="mode === 'grid' ? GridIconActive : GridIcon" alt="grid" />
        </button>

        <button @click="mode = 'list'" :class="{ active: mode === 'list' }">
          <img :src="mode === 'list' ? ListIconActive : ListIcon" alt="list" />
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
