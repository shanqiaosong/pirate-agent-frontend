<script setup>
import { onMounted, ref } from 'vue';
import axios from 'axios';
const name = ref('');
const loading = ref(false);
const result = ref(null);
const error = ref(false);
const log = ref('');
const recent = ref([]);

function formatFileSize(sizeInMB, decimalPlaces = 2) {
  // 检查输入是否为有效数字
  if (typeof sizeInMB !== 'number' || isNaN(sizeInMB)) {
    return 'Invalid size';
  }

  // 如果小于 1GB，保持 MB 单位
  if (sizeInMB < 1024) {
    return `${sizeInMB.toFixed(decimalPlaces)} MB`;
  }

  // 转换为 GB
  const sizeInGB = sizeInMB / 1024;

  // 根据大小调整精度
  if (sizeInGB >= 100) {
    // 大文件（≥100GB）显示整数
    return `${Math.round(sizeInGB)} GB`;
  } else if (sizeInGB >= 10) {
    // 中等文件（10GB-99.99GB）显示一位小数
    return `${sizeInGB.toFixed(1)} GB`;
  } else {
    // 小文件（<10GB）显示两位小数
    return `${sizeInGB.toFixed(decimalPlaces)} GB`;
  }
}

async function doSearch(type) {
  const trimmed = name.value.trim();
  if (!trimmed) {
    return;
  }
  loading.value = true;
  result.value = null;
  error.value = false;
  log.value = '';
  try {
    await axios.get('/api/film', {
      params: {
        name: trimmed,
        type
      }
    });
    while(true) {
      const { data } = await axios.get('/api/filmPoll', {
        params: {
          name: trimmed,
          type
        }
      });
      log.value = data.log;
      if (data.status === 'done') {
        loading.value = false;
        result.value = data.result;
        return;
      } else if (data.status === 'error') {
        error.value = true;
        return;
      }
      await new Promise(resolve => setTimeout(resolve, 1000));
    }
  } catch (e) {
    console.error(e);
    loading.value = false;
  }

}

function returnHome() {
  loading.value = false;
  error.value = false;
  result.value = null;
  log.value = '';
}

onMounted(async () => {
  console.log(111);
  const { data } = await axios.get('/api/recent');
  recent.value = data.map(({ name }) => name);
});

function formatDate(date) {
  const d = new Date(date * 1000);
  const year = d.getFullYear();
  const month = String(d.getMonth() + 1).padStart(2, '0');
  const day = String(d.getDate()).padStart(2, '0');
  return `${year}-${month}-${day}`;
}

</script>

<template>
  <div class="wrapper">
    <template v-if="loading">
      <div class="log">
        {{log || 'loading'}}
      </div>
      <div v-if="error" class="button" @click="returnHome">返回</div>
    </template>
    <template v-else-if="result">
      <div v-if="!result.length">
        无结果
      </div>
      <div class="results" v-else>
        <div v-for="item in result" :key="item.id" class="item">
          <span class="tag">{{formatFileSize(item.size)}}</span>
          <span class="tag">{{item.leechers}}</span>
          <span class="tag">{{formatDate(item.added)}}</span>
          <a class="magnet" :href="'magnet:?xt=urn:btih:'+item.info_hash">{{item.name}}</a>
        </div>
      </div>
      <div class="button" @click="returnHome">返回</div>
    </template>
    <template v-else>
      <textarea
      @keydown.enter.prevent="doSearch(0)" placeholder="输入电影、电视剧名" class="input" v-model="name"/>
      <div class="recent_wrapper">
        最近搜索
        <div class="recent" v-for="(item, index) in recent" :key="index" @click="name = item">
          {{item}}
        </div>
      </div>
      <div class="button" @click="doSearch(0)" :class="!name && 'loading'">movie</div>
      <div class="button" @click="doSearch(1)" :class="!name && 'loading'">porn</div>
    </template>
  </div>
</template>

<style scoped>
.input {
  border: 0;
  background: transparent;
  outline: 0;
  font-size: 48px;
  font-weight: 800;
  text-align: center;
  width: 100%;
  padding: 8px;
  height: 40vh;
}
.wrapper {
  height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 12px;
  gap: 24px;
  overflow: auto;
}
.button {
  border: 1px solid #333333;
  border-radius: 4px;
  padding: 6px 24px;
  color: #333333;
  transition: all 0.3s;
  cursor: default;
}
.button:not(.loading):hover {
  border-color: #666666;
  color: #666666;
}
.button:not(.loading):active {
  border-color: #333333;
  color: #ffffff;
  background: #333333;
}
.button.loading {
  border-color: #909090;
  color: #909090;
}
.tag {
  border-radius: 4px;
  background: #434343;
  color: white;
  padding: 2px 4px;
  font-size: 12px;
  margin-right: 4px;
  white-space: nowrap;
}
.item {
  margin-bottom: 12px;
}
.magnet {
  color: #434343;
  word-break: break-all;
}
.log {
  white-space: pre;
  text-align: center;
}
.results {
  height: 60vh;
  overflow: auto;
}
.recent {
  color: #333333;
  font-weight: 400;
}
.recent:hover {
  text-decoration: underline;
}
.recent_wrapper {
  text-align: center;
  color: #909090;
  font-weight: 800;
  cursor: default;
}
</style>
