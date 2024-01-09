<template>
  <div class="sm:flex md:w-[1400px]">
    <h1 class="mx-auto">ALL THE LATEST FROM AEG</h1>
  </div>
  <div class="sm:flex p-5">
    <div class="md:flex sm:flex-shrink-0 px-auto">
      <Article
        v-for="menu in props.menuData"
        class="flex-col max-w-[420px] p-5"
      >
        <template #thumbnail>
          <img
            :src="getImageUrl(menu.thumbnail)"
            class="md:w-[380px] md:h-[287px] rounded"
          />
        </template>
        <template #title>
          <h1 class="pt-5 text-wrap">
            {{ menu.title }}
          </h1>
        </template>
        <template #description>
          <p class="py-3 text-wrap text-pretty">
            {{ menu.description }}
          </p>
        </template>
        <template #moreLink>
          <a :href="menu.url">Read More</a>
        </template>
      </Article>
    </div>
  </div>
</template>

<script setup>
import { onMounted } from "vue";
import Article from "./Article.vue";
const props = defineProps({
  menuData: {
    type: Array,
    required: true,
  },
});
const getImageUrl = (imgUrl) => {
  let url = imgUrl;
  if (!imgUrl) {
    url = `../assets/empty-img-placeholder.jpg`;
  }
  return new URL(`${url}`, import.meta.url).href;
};
onMounted(() => {
  console.log("menuData", props.menuData);
});
</script>

<style lang="scss" scoped></style>
