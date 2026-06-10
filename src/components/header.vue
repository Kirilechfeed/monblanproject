<script setup>
import { ref } from "vue";
import { VueDatePicker } from "@vuepic/vue-datepicker";
import "@vuepic/vue-datepicker/dist/main.css";
import Logo from "@/assets/img/Group 1.svg";
const dateFrom = ref(null);
const dateTo = ref(null);
</script>

<template>
  <header class="header">
    <div class="header-container">
      <img class="header-logo" :src="Logo" alt="" />
      <div class="header-container__content">
        <div class="header-container__title">
          <h3>monblanproject</h3>
          <a href="#">Start on 17-02-2016</a>
        </div>
        <div class="header-container__info info">
          <div class="info-posts"><span>870</span> posts</div>
          <div class="info-followers"><span>11,787</span> followers</div>
          <div class="info-following"><span>112</span> following</div>
        </div>
        <div class="header-container__date">
          <p>Date</p>
          <VueDatePicker
            :time-config="{ enableTimePicker: false }"
            class="custom-date-picker"
            v-model="dateFrom"
            placeholder="From"
            style="--dp-button-height: 28px"
          ></VueDatePicker>
          <VueDatePicker
            :time-config="{ enableTimePicker: false }"
            class="custom-date-picker"
            v-model="dateTo"
            placeholder="To"
            style="--dp-button-height: 28px"
          ></VueDatePicker>
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
header {
  background-color: rgba(255, 255, 255, 0.67);
  padding: 20px;
  text-align: center;
  box-shadow:
    0 4px 12px rgba(0, 0, 0, 0.12),
    inset 0 20px 12px rgba(0, 0, 0, 0.12);
}
.header-container {
  max-width: 1000px;
  margin: 0 auto;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}
.header-logo {
  position: absolute;
  left: 0;
}
.header-container__content {
  display: flex;
  flex-direction: column;
  gap: 16px;
}
.header-container__title {
  display: flex;
  gap: 20px;
  align-items: center;
}
.custom-date-picker {
  max-width: 162px;
  --dp-button-height: 28px;
}
.header-container__title h3 {
  font-family: "Montserrat", sans-serif;
  font-size: 24px;
  font-weight: 500;
}
.header-container__title a {
  padding: 6px 12px;
  border: 1px solid #3d8eda;
  border-radius: 2px;
  font-size: 13px;
  color: #3d8eda;
}
.header-container__info {
  display: flex;
  gap: 20px;
  font-size: 14px;
}
.header-container__info span {
  font-weight: 700;
}

.header-container__date {
  display: flex;
  gap: 8px;
  align-items: center;
}

@media (max-width: 768px) {
  header {
    padding: 16px 12px;
  }

  .header-container {
    position: static;
    flex-direction: column;
    align-items: stretch;
    justify-content: flex-start;
    gap: 16px;
    padding-left: 0;
  }

  .header-logo {
    position: relative;
    left: auto;
    width: 120px;
    margin: 0 auto;
  }

  .header-container__title {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }

  .header-container__info {
    flex-wrap: wrap;
    justify-content: space-between;
    gap: 12px;
  }

  .header-container__date {
    flex-wrap: wrap;
    align-items: stretch;
  }

  .custom-date-picker {
    max-width: 100%;
    width: 100%;
  }
}

@media (max-width: 560px) {
  .header-container__date {
    gap: 6px;
  }

  .header-container__title h3 {
    font-size: 20px;
  }

  .header-container__title a {
    font-size: 12px;
  }
}
</style>
