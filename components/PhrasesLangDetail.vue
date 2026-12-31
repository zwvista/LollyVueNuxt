<template>
  <v-dialog v-model="showDialog" max-width="750px">
    <v-card class="p-2">
      <v-text-field label="id" type="text" v-model="item.id" disabled />
      <v-text-field label="phrase" type="text" v-model="item.phrase" />
      <v-text-field label="translation" type="text" v-model="item.translation" />
      <v-card-actions>
        <v-spacer />
        <v-btn variant="elevated" color="info" @click="showDialog=false">Cancel</v-btn>
        <v-btn variant="elevated" color="info" @click="save()">Save</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup lang="ts">
  import { PhrasesLangService } from '@/shared/view-models/wpp/phrases-lang.service';
  import { SettingsService } from '@/shared/view-models/misc/settings.service';
  import { defineModel, defineProps, ref } from "vue";
  import { MLangPhrase } from '@/shared/models/wpp/lang-phrase';

  const phrasesLangService = ref(container.resolve(PhrasesLangService));
  const settingsService = ref(container.resolve(SettingsService));

  const showDialog = defineModel();
  const {id} = defineProps({id: Number});
  const itemOld = phrasesLangService.value.langPhrases.find(value => value.id === id);
  const item = ref(itemOld ? Object.create(itemOld) as MLangPhrase : phrasesLangService.value.newLangPhrase());

  const save = async () => {
    item.value.phrase = settingsService.value.autoCorrectInput(item.value.phrase);
    await (item.value.id ? phrasesLangService.value.update(item.value) : phrasesLangService.value.create(item.value));
    showDialog.value = false;
  };
</script>

<style>
  /*@import '../../assets/common.css';*/
</style>
