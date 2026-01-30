<script setup lang="ts">
import { onMounted, ref, watch, type Ref } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import jQuery from 'jquery';
const isShowViteLink = ref(false)
const title = ref('Vite + Vue')
const viteLink = ref('https://vite.dev')
const showHideList = [
  {
    selector: 'vite-link',
    isShow: isShowViteLink
  }
]

const textBindList = [
  {
    selector: 'title',
    text: title
  }
]

type AttributeBindItem<T> = {
  selector: string,
  attribute: string,
  state: Ref<T>,
  handler?: (el: JQuery<HTMLElement>,row: AttributeBindItem<T>) => void
}

const attrBindRow = <T>(item: AttributeBindItem<T>) => item

const hrefHandler = (el: JQuery<HTMLElement>, row: AttributeBindItem<string>) => {
  el.attr(row.attribute, row.state.value)
}

const disabledHandler = (el: JQuery<HTMLElement>, row: AttributeBindItem<boolean>) => {
  if (row.state.value) {
    el.attr(row.attribute, row.attribute)
  } else {
    el.removeAttr(row.attribute)
  }
}

const attributeBindList = [
  attrBindRow({
    selector: 'vue-link',
    attribute: 'href',
    state: viteLink,
    handler: hrefHandler
  }),
  attrBindRow({
    selector: 'disable-btn',
    attribute: 'disabled',
    state: isShowViteLink,
    handler: disabledHandler
  })
]


const eventBindList = [
  {
    selector: 'switch-btn',
    event: 'click',
    handler: (event: Event) => {
      console.log('event: ', event);
      isShowViteLink.value = !isShowViteLink.value
    }
  }
]

onMounted(() => {
  showHideList.forEach(item => {
    watch(item.isShow, (newValue) => {
      if (newValue) {
        jQuery(`.${item.selector}`).show()
      } else {
        jQuery(`.${item.selector}`).hide()
      }
    }, { immediate: true })
  })
  textBindList.forEach(item => {
    watch(item.text, (newValue) => {
      jQuery(`.${item.selector}`).text(newValue)
    }, { immediate: true })
  })
  attributeBindList.forEach(item => {
    watch(item.state, () => {
      if (item.handler) {
        item.handler(jQuery(`.${item.selector}`),item as any)
      }
    }, { immediate: true })
  })
  eventBindList.forEach(item => {
    jQuery(`.${item.selector}`).on(item.event, item.handler)
  })
})
</script>

<template>
  <div>
    <a href="https://vite.dev" class="vite-link" target="_blank">
      <img src="/vite.svg" class="logo" alt="Vite logo" />
    </a>
    <a href="https://vuejs.org/" class="vue-link" target="_blank">
      <img src="./assets/vue.svg" class="logo vue" alt="Vue logo" />
    </a>
    <!-- 标题 -->
    <p class="title">标题</p>
    <button class="switch-btn">switch</button>
    <button class="disable-btn">disable</button>
  </div>
  <HelloWorld msg="Vite + Vue" />
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>