<template>
  <v-dialog v-model="showDialog" max-width="750px">
    <v-card class="p-2">
      <v-text-field label="id" type="text" v-model="item.id" disabled />
      <v-text-field label="word" type="text" v-model="item.word" />
      <v-text-field label="note" type="text" v-model="item.note" />
      <v-text-field label="famiid" type="text" v-model="item.famiid" disabled />
      <v-text-field label="accuracy" type="text" v-model="item.accuracy" disabled />
      <v-card-actions>
        <v-spacer />
        <v-btn variant="elevated" color="info" @click="showDialog=false">Cancel</v-btn>
        <v-btn variant="elevated" color="info" @click="save()">Save</v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<script setup lang="ts">
  import { WordsLangService } from '@/shared/view-models/wpp/words-lang.service';
  import { SettingsService } from '@/shared/view-models/misc/settings.service';
  import { defineModel, defineProps, ref } from "vue";
  import { MLangWord } from "@/shared/models/wpp/lang-word";

  const wordsLangService = ref(container.resolve(WordsLangService));
  const settingsService = ref(container.resolve(SettingsService));

  const showDialog = defineModel();
  const {id} = defineProps({id: Number});
  const itemOld = wordsLangService.value.langWords.find(value => value.id === id);
  const item = ref(itemOld ? Object.create(itemOld) as MLangWord : wordsLangService.value.newLangWord());

  const save = async () => {
    item.value.word = settingsService.value.autoCorrectInput(item.value.word);
    await (item.value.id ? wordsLangService.value.update(item.value) : wordsLangService.value.create(item.value));
    showDialog.value = false;
  };
</script>

<style>
  /*@import '../../assets/common.css';*/
</style>
