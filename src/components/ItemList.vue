<template>
  <div
    :class="[
      'item-list',
      mode === 'grid' ? 'item-list--grid' : 'item-list--list',
    ]"
  >
    <div v-for="item in items" :key="item.id" class="item-list__item">
      <div class="item-list__card">
        <div class="item-list__thumb">
          <img :src="item.img" :alt="item.title" class="item-list__photo" />
        </div>
        <div class="item-list__info item-list__info--today">
          <span>Today</span>
          <div
            :class="[
              'item-list__counts',
              { 'item-list__counts--grid': mode === 'grid' },
            ]"
          >
            <span><img :src="likeIcon" alt="" />{{ item.countLikeDay }}</span>
            <span
              ><img :src="commentIcon" alt="" />{{ item.countCommentDay }}</span
            >
          </div>
        </div>
        <div class="item-list__info item-list__info--date">
          <span>{{ item.date }}</span>
          <div
            :class="[
              'item-list__counts',
              { 'item-list__counts--grid': mode === 'grid' },
            ]"
          >
            <span><img :src="likeIcon" alt="" />{{ item.countLikeDay }}</span>
            <span
              ><img :src="commentIcon" alt="" />{{ item.countCommentDay }}</span
            >
          </div>
        </div>
        <div
          :class="[
            'item-list__image',
            { 'item-list__image--grid': mode === 'grid' },
          ]"
        >
          <span>Image upload</span>
          <span>{{ item.uploadDate }}</span>
        </div>
      </div>
    </div>
  </div>
  <button class="load-more">LOAD MORE</button>
</template>

<script setup>
import { computed, ref } from "vue";
import likeIcon from "@/assets/img/like.svg";
import commentIcon from "@/assets/img/comment.svg";

const props = defineProps({
  view: { type: String, default: "list" },
});

const mode = computed(() => props.view);

const items = ref([
  {
    id: 1,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/1.png", import.meta.url).href,
  },
  {
    id: 2,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/2.png", import.meta.url).href,
  },
  {
    id: 3,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/3.png", import.meta.url).href,
  },
  {
    id: 4,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/4.png", import.meta.url).href,
  },
  {
    id: 5,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/5.png", import.meta.url).href,
  },
  {
    id: 6,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/6.png", import.meta.url).href,
  },
  {
    id: 7,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/7.png", import.meta.url).href,
  },
  {
    id: 8,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/8.png", import.meta.url).href,
  },
  {
    id: 9,
    countLikeDay: 128,
    countCommentDay: 31,
    date: "17-02-2016",
    countDateLike: 67,
    countDateComment: 22,
    uploadDate: "11-04-2016",
    img: new URL("../assets/img/9.png", import.meta.url).href,
  },
]);
</script>

<style scoped>
.item-list--list .item-list__item {
  display: block;
  margin-bottom: 12px;
  overflow: auto;
}
.item-list--grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 12px;
}
.item-list--grid .item-list__item {
  width: auto;
}
.item-list--list .item-list__card {
  background: #fff;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 500;
  padding-right: 80px;
}

.item-list--grid .item-list__card {
  background: #fff;
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-auto-rows: auto;
  gap: 8px;
  align-items: start;
  padding-right: 0;
}
.item-list__thumb {
  max-width: 86px;
  max-height: 86px;
}
.item-list__photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
  margin-bottom: 8px;
}
.item-list__counts {
  display: flex;
  gap: 20px;
  font-size: 14px;
}
.item-list__counts--grid {
  display: flex;
  flex-direction: column;
  gap: 6px;
}
.item-list__counts span {
  display: flex;
  gap: 4px;
}
h3 {
  margin: 0 0 6px 0;
  font-size: 16px;
}
p {
  margin: 0;
  color: #555;
  font-size: 14px;
}
.item-list__info {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
.item-list__image {
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.item-list--grid .item-list__thumb {
  grid-column: 1 / -1;
  width: 100%;
  max-width: none;
  max-height: none;
}

.item-list--grid .item-list__photo {
  width: 100%;
  height: auto;
  object-fit: cover;
  margin-bottom: 8px;
}

.item-list--grid .item-list__info--today {
  grid-column: 1 / 2;
  padding: 0 8px;
}

.item-list--grid .item-list__info--date {
  grid-column: 2 / 3;
  justify-self: end;
  padding: 0 8px;
}

.item-list--grid .item-list__image--grid {
  display: flex;
  justify-content: space-between;
  flex-direction: row;
  align-items: center;
  width: 100%;
  padding: 0 8px;
  grid-column: 1 / -1;
}

.load-more {
  display: block;
  margin: 20px auto;
  padding: 2px 26px;
  color: #929292;
  border: 1px solid #555;
  border-radius: 14px;
  cursor: pointer;
  font-weight: 500;
  width: min(240px, 100%);
}

@media (max-width: 1024px) {
  .item-list--grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (max-width: 768px) {
  .item-list--grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .item-list--list .item-list__card {
    flex-direction: column;
    align-items: stretch;
    justify-content: flex-start;
    gap: 12px;
    padding: 16px;
  }

  .item-list--list .item-list__thumb {
    max-width: 100%;
  }

  .item-list--grid .item-list__card {
    grid-template-columns: 1fr;
  }

  .item-list--grid .item-list__info--today,
  .item-list--grid .item-list__info--date,
  .item-list--grid .item-list__image--grid {
    grid-column: 1 / -1;
    justify-self: stretch;
    padding: 0 8px;
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
  }

  .item-list__counts--grid {
    display: flex;
    flex-direction: row;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
  }

  .item-list--grid .item-list__image--grid {
    flex-wrap: wrap;
    gap: 8px;
  }
}

@media (max-width: 560px) {
  .item-list--grid {
    grid-template-columns: 1fr;
  }

  .item-list__counts,
  .item-list__counts--grid {
    flex-wrap: wrap;
    gap: 10px;
  }

  .item-list--list .item-list__card {
    padding: 12px;
  }

  .item-list--grid .item-list__info--today,
  .item-list--grid .item-list__info--date {
    padding: 0 8px;
  }
}
</style>
