<script setup>

import { ref, provide, onMounted } from 'vue'


import Headline from './components/Headline.vue'

const items = ref([])
provide('items', items)


// function load data as json from google spreadsheet
async function fetchSheet(sheetId, sheetName, query = null) {
  let url = `https://docs.google.com/spreadsheets/d/${sheetId}/gviz/tq?tqx=out:json&sheet=${encodeURIComponent(sheetName)}`;
  if (query) url += `&tq=${encodeURIComponent(query)}`;
  
  const res = await fetch(url);
  const text = await res.text();
  const json = JSON.parse(text.match(/setResponse\((.*)\);?$/s)[1]);
  
  const cols = json.table.cols.map(c => c.label || c.id);
  return json.table.rows.map(row => {
    const obj = {};
    row.c.forEach((cell, i) => {
      let value = cell ? cell.v : null;
      // Parsing date stringhe "Date(YYYY,M,D)"
      if (typeof value === 'string' && value.startsWith('Date(')) {
        const [y, m, d] = value.match(/\d+/g).map(Number);
        value = new Date(y, m, d);
      }
      obj[cols[i]] = value;
    });
    return obj;
  });
}


onMounted(async () => {
  items.value = await fetchSheet('1guiLR6hOJUMbk65D8spCMiYuer_1c9zNdk2C8HHhlLU', 'projects')
  console.log(items.value)
})

</script>

<template>
  <main v-if="items" class="min-h-screen flex flex-col items-center justify-center px-4">
    <RouterLink to="/">
      <Headline />
    </RouterLink>
    <nav class="mb-8">
      <RouterLink to="/portfolio" class="underline hover:no-underline">Portfolio</RouterLink>
    </nav>
    <RouterView />
  </main>
</template>
