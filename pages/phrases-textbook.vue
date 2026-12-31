<template>
  <div>
    <v-toolbar>
      <v-select :items="settingsService.phraseFilterTypes" item-title="label" v-model="phrasesUnitService.filterType" @update:modelValue="onRefresh" />
      <v-text-field label="Filter" type="text" v-model="phrasesUnitService.filter" @keyup.enter="onRefresh" />
      <v-select :items="settingsService.textbookFilters" item-title="label" v-model="phrasesUnitService.textbookFilter" @update:modelValue="onRefresh" />
      <v-btn variant="elevated" prepend-icon="fa-refresh" color="info" @click="onRefresh()">Refresh</v-btn>
    </v-toolbar>
    <div class="text-xs-center">
      <v-row justify="center" align="center">
        <v-col cols="12" md="3">
          <v-select
            :items="settingsService.usrowsperpageoptions"
            v-model="phrasesUnitService.rows"
            label="Rows per page"
            style="width: 125px"
            @update:modelValue="rowsChange"
           />
        </v-col>
        <v-pagination
          v-model="phrasesUnitService.page"
          :length="pageCount"
          :total-visible="20"
          @update:modelValue="onRefresh"
        ></v-pagination>
      </v-row>
    </div>
    <v-data-table
      :headers="headers"
      :items="phrasesUnitService.textbookPhrases"
      :items-per-page="-1"
      hide-default-footer
      class="elevation-1"
      item-key="id"
    >
      <template v-slot:item.actions="{ item, index }">
        <v-tooltip text="Delete" location="top">
          <template v-slot:activator="{ props }">
            <v-btn v-bind="props" icon="fa-trash" color="error" @click="deletePhrase(item)"></v-btn>
          </template>
        </v-tooltip>
        <v-tooltip text="Edit" location="top">
          <template v-slot:activator="{ props }">
            <v-btn v-bind="props" icon="fa-edit" color="info" @click.stop="showDetailDialog(item.id)"></v-btn>
          </template>
        </v-tooltip>
        <v-tooltip text="Speak" location="top">
          <template v-slot:activator="{ props }">
            <v-btn v-bind="props" icon="fa-volume-up" color="info" @click="settingsService.speak(item.phrase)" v-show="settingsService.selectedVoice"></v-btn>
          </template>
        </v-tooltip>
        <v-tooltip text="Copy" location="top">
          <template v-slot:activator="{ props }">
            <v-btn v-bind="props" icon="fa-copy" color="info" v-clipboard:copy="item.phrase"></v-btn>
          </template>
        </v-tooltip>
        <v-tooltip text="Google Phrase" location="top">
          <template v-slot:activator="{ props }">
            <v-btn v-bind="props" icon="fa-brands fa-google" color="info" @click="googlePhrase(item.phrase)"></v-btn>
          </template>
        </v-tooltip>
      </template>
    </v-data-table>
    <div class="text-xs-center">
      <v-row justify="center" align="center">
        <v-col cols="12" md="3">
          <v-select
            :items="settingsService.usrowsperpageoptions"
            v-model="phrasesUnitService.rows"
            label="Rows per page"
            style="width: 125px"
            @update:modelValue="rowsChange"
           />
        </v-col>
        <v-pagination
          v-model="phrasesUnitService.page"
          :length="pageCount"
          :total-visible="20"
          @update:modelValue="onRefresh"
        ></v-pagination>
      </v-row>
    </div>
    <PhrasesTextbookDetail v-if="showDetail" v-model="showDetail" :id="detailId"></PhrasesTextbookDetail>
  </div>
</template>

<script setup lang="ts">
  const appService = ref(container.resolve(AppService));
  const phrasesUnitService = ref(container.resolve(PhrasesUnitService));
  const settingsService = ref(container.resolve(SettingsService));
  const showDetail = ref(false);
  const detailId = ref(0);

  const headers = ref([
    { title: 'id', sortable: false, key: 'id' },
    { title: 'textbookname', sortable: false, key: 'textbookname' },
    { title: 'unit', sortable: false, key: 'unitstr' },
    { title: 'part', sortable: false, key: 'partstr' },
    { title: 'seqnum', sortable: false, key: 'seqnum' },
    { title: 'phraseid', sortable: false, key: 'phraseid' },
    { title: 'phrase', sortable: false, key: 'phrase' },
    { title: 'translation', sortable: false, key: 'translation' },
    { title: 'actions', sortable: false, key: 'actions' },
  ])
  const pageCount = ref(1);

  const onRefresh = async () => {
    // https://stackoverflow.com/questions/4228356/integer-division-with-remainder-in-javascript
    await phrasesUnitService.value.getDataInLang();
    pageCount.value = (phrasesUnitService.value.textbookPhraseCount + phrasesUnitService.value.rows - 1) / phrasesUnitService.value.rows >> 0;
  };

  (async () => {
    await appService.value.getData();
    await onRefresh();
  })();

  const rowsChange = async (rows: number) => {
    phrasesUnitService.value.page = 1;
    await onRefresh();
  };

  const deletePhrase = async (item: MUnitPhrase) => {
    await phrasesUnitService.value.delete(item);
  };

  const googlePhrase = (phrase: string) => {
    googleString(phrase);
  };

  const showDetailDialog = (id: number) => {
    detailId.value = id;
    showDetail.value = true;
  };
</script>

<style>
  /*@import '../../assets/common.css';*/
</style>
