<template>
  <v-dialog v-model="showDialog" max-width="750px">
    <v-card class="p-2">
      <v-text-field label="id" type="text" v-model="item.id" disabled />
      <v-text-field label="textbook" type="text" v-model="item.textbookname" disabled />
      <v-select label="unit" :items="settingsService.units" item-title="label" v-model="item.unit" />
      <v-select label="part" :items="settingsService.parts" item-title="label" v-model="item.part" />
      <v-text-field label="seqnum" type="text" v-model="item.seqnum" />
      <v-text-field label="wordid" type="text" v-model="item.wordid" disabled />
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
  import { SettingsService } from '@/shared/view-models/misc/settings.service';
  import { WordsUnitService } from '@/shared/view-models/wpp/words-unit.service';
  import { defineModel, defineProps, ref } from "vue";
  import { MUnitWord } from "@/shared/models/wpp/unit-word";

  const wordsUnitService = ref(container.resolve(WordsUnitService));
  const settingsService = ref(container.resolve(SettingsService));

  const showDialog = defineModel();
  const {id} = defineProps({id: Number});
  const item = ref(Object.create(wordsUnitService.value.textbookWords.find(value => value.id === id)!) as MUnitWord);

  const save = async () => {
    item.value.word = settingsService.value.autoCorrectInput(item.value.word);
    await wordsUnitService.value.update(item.value);
    showDialog.value = false;
  };
</script>

<style>
  /*@import '../../assets/common.css';*/
</style>
