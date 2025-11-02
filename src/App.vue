<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { renderToHtml } from '@hui/agui-render';

const widgetHtml = ref('');
const renderErrors = ref<string[]>([]);

onMounted(() => {
  const aiGeneratedJson = {
  "type": "Card",
  "size": "sm",
  "children": [
    {
      "type": "Image",
      "src": "https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=400",
      "alt": "K-POP",
      "height": 180,
      "fit": "cover",
      "flush": true
    },
    {
      "type": "Col",
      "padding": {
        "y": 2
      },
      "children": [
        {
          "type": "Row",
          "key": "retrovinyl",
          "align": "center",
          "gap": 3,
          "children": [
            {
              "type": "Caption",
              "value": "1"
            },
            {
              "type": "Image",
              "src": "https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=40"
            },
            {
              "type": "Col",
              "flex": "auto",
              "gap": 0,
              "children": [
                {
                  "type": "Text",
                  "value": "retrovinyl",
                  "weight": "semibold"
                },
                {
                  "type": "Text",
                  "value": "Erik Mclean",
                  "size": "sm",
                  "color": "secondary"
                }
              ]
            },
            {
              "type": "Button",
              "iconStart": "play",
              "variant": "ghost"
            }
          ]
        },
        {
          "type": "Row",
          "key": "neon-polaroid",
          "align": "center",
          "gap": 3,
          "children": [
            {
              "type": "Caption",
              "value": "2"
            },
            {
              "type": "Image",
              "src": "https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=40"
            },
            {
              "type": "Col",
              "flex": "auto",
              "gap": 0,
              "children": [
                {
                  "type": "Text",
                  "value": "Neon Polaroid",
                  "weight": "semibold"
                },
                {
                  "type": "Text",
                  "value": "Efe Kurnaz",
                  "size": "sm",
                  "color": "secondary"
                }
              ]
            },
            {
              "type": "Button",
              "iconStart": "play",
              "variant": "ghost"
            }
          ]
        },
        {
          "type": "Row",
          "key": "morning-grain",
          "align": "center",
          "gap": 3,
          "children": [
            {
              "type": "Caption",
              "value": "3"
            },
            {
              "type": "Image",
              "src": "https://images.unsplash.com/photo-1511379938547-c1f69419868d?w=40"
            },
            {
              "type": "Col",
              "flex": "auto",
              "gap": 0,
              "children": [
                {
                  "type": "Text",
                  "value": "Morning Grain",
                  "weight": "semibold"
                },
                {
                  "type": "Text",
                  "value": "Reinhart Julian",
                  "size": "sm",
                  "color": "secondary"
                }
              ]
            },
            {
              "type": "Button",
              "iconStart": "play",
              "variant": "ghost"
            }
          ]
        }
      ]
    },
    {
      "type": "Button",
      "label": "View playlist",
      "variant": "outline"
    }
  ]
}

  const { html, errors } = renderToHtml(aiGeneratedJson);
  
  if (errors.length > 0) {
    renderErrors.value = errors;
  } else {
    widgetHtml.value = html;
  }
});
</script>

<template>
  <div class="my-container">
    <!-- 使用 v-html 来渲染动态生成的HTML -->
    <div v-if="widgetHtml" v-html="widgetHtml"></div>
    <!-- 如果有错误，则显示错误信息 -->
    <div v-else-if="renderErrors.length > 0" class="error-panel">
      <h3>渲染组件时出错：</h3>
      <ul>
        <li v-for="(error, index) in renderErrors" :key="index">{{ error }}</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.error-panel {
  color: red;
  border: 1px solid red;
  padding: 1rem;
  border-radius: 8px;
}
.my-container {
  margin-top: 2rem;
}
</style>
