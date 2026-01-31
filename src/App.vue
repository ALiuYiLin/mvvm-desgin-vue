<script setup lang="ts">
import { onMounted, ref, watch, type Ref } from 'vue';
import HelloWorld from './components/HelloWorld.vue'
import jQuery from 'jquery';
const isShowViteLink = ref(false)
const title = ref('Vite + Vue')
const viteLink = ref('https://vite.dev')



type StateBindItem<T> = {
  selector: string,
  state: Ref<T>,
  className?: string,
  attribute?: string,
  handler?: (el: JQuery<HTMLElement>,row: StateBindItem<T>) => void
}


const stateBindRow = <T>(item: StateBindItem<T>) => item


const showHideHandler = (el: JQuery<HTMLElement>, row: StateBindItem<boolean>) => {
  if (row.state.value) {
    el.show()
  } else {
    el.hide()
  }
}

const textHandler = (el: JQuery<HTMLElement>, row: StateBindItem<string>) => {
  el.text(row.state.value)
}

const hrefHandler = (el: JQuery<HTMLElement>, row: StateBindItem<string>) => {
  if (row.attribute) {
    el.attr(row.attribute, row.state.value)
  }
}

const disabledHandler = (el: JQuery<HTMLElement>, row: StateBindItem<boolean>) => {
  if (!row.attribute) {
    return
  }
  if (row.state.value) {
    el.attr(row.attribute, row.attribute)
  } else {
    el.removeAttr(row.attribute)
  }
}

const classNameHandler = (el: JQuery<HTMLElement>, row: StateBindItem<boolean>) => {
  if(row.state.value){
    el.addClass(row.className || '')
  }
  else{
    el.removeClass(row.className)
  }
}

const composeHandlers = <T>(...handlers: ((el: JQuery<HTMLElement>, row: StateBindItem<T>) => void)[]) => {
  return (el: JQuery<HTMLElement>, row: StateBindItem<T>) => {
    handlers.forEach(h => h(el, row))
  }
}


// type bindItem<T> = {
//   state: Ref<T>,
//   selectors: string[],
//   className?: string,
//   attribute?: string,
//   handler?: (els: JQuery<HTMLElement>[],row: bindItem<T>) => void
// }


// type NewStateBindItem<T> = {
//   state: Ref<T>,
//   bind: {
//         selectors: string[],
//         className?: string,
//         attribute?: string,
//         handler?: (els: JQuery<HTMLElement>[],row: bindItem<T>) => void
//       }[]
// }





// const newStateBindRow = <T>(item: NewStateBindItem<T>) => item

// const newHrefHandler = (els: JQuery<HTMLElement>[], row: bindItem<string>) => {
//   els.forEach(el => {
//     if (row.attribute) {
//       el.attr(row.attribute, row.state.value)
//     }
//   })
// }


// const newBindList = [
//   newStateBindRow({
//     state: isShowViteLink,
//     bind: [
//       {
//         selectors: ['vite-link','vue-link'],
//         attribute: 'href',
//         handler: newHrefHandler
//       }
//     ]
//   }),
// ]


// /**
//  * 状态绑定列表
//  * 
//  * 
//  * {
//  *  state: Ref<T>状态值
//  *  bind:[
//  *  {
//  *    selector: ['vite-link','vue-link'],
//  *    attribute: 'href',
//  *    handler: hrefHandler
//  *  },
//  *  {
//  *    selector: 'disable-btn',
//  *    attribute: 'disabled',
//  *    className: 'gray',
//  *    handler: composeHandlers(disabledHandler, classNameHandler)
//  *   }
//  * ] 
//  * }
//  * 
//  * 
//  * 
//  */
const stateBindList = [
  stateBindRow({
    selector: 'vite-link',
    state: isShowViteLink,
    handler: showHideHandler
  }),
  stateBindRow({
    selector: 'title',
    state: title,
    handler: textHandler
  }),
  stateBindRow({
    selector: 'vue-link',
    attribute: 'href',
    state: viteLink,
    handler: hrefHandler
  }),
  stateBindRow({
    selector: 'disable-btn',
    attribute: 'disabled',
    className: 'gray',
    state: isShowViteLink,
    handler: composeHandlers(disabledHandler, classNameHandler)
  })
]


const eventBindList = [
  {
    selector: 'switch-btn',
    event: 'click',
    handler: (event: Event) => {
      isShowViteLink.value = !isShowViteLink.value
    }
  }
]

onMounted(() => {
  stateBindList.forEach(item=>{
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
    <input type="text" v-model="title" />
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
