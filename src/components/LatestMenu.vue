<template>
  <div class="sm:flex p-5">
    <div class="md:flex sm:flex-shrink-0 px-auto">
      <Article
        v-for="menu in props.menuData"
        class="flex-col max-w-[420px] p-5"
      >
        <template #thumbnail>
          <img :src="getImageUrl(menu.thumbnail)" />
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
  return new URL(`${imgUrl}`, import.meta.url).href;
};
onMounted(() => {
  console.log("menuData", props.menuData);
});
</script>

<style lang="scss" scoped></style>
