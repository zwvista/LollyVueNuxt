<template>
  <v-dialog v-model="showDialog" max-width="750px">
    <v-card class="p-2">
      <v-text-field label="id" type="text" v-model="item.id" disabled />
      <v-select label="unit" :items="settingsService.units" item-title="label" v-model="item.unit" />
      <v-select label="part" :items="settingsService.parts" item-title="label" v-model="item.part" />
      <v-text-field label="seqnum" type="text" v-model="item.seqnum" />
      <v-text-field label="phraseid" type="text" v-model="item.phraseid" disabled />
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
  import { PhrasesUnitService } from '@/shared/view-models/wpp/phrases-unit.service';
  import { SettingsService } from '@/shared/view-models/misc/settings.service';
  import { defineModel, defineProps, ref } from "vue";
  import { MUnitPhrase } from '@/shared/models/wpp/unit-phrase';

  const phrasesUnitService = ref(container.resolve(PhrasesUnitService));
  const settingsService = ref(container.resolve(SettingsService));

  const showDialog = defineModel();
  const {id} = defineProps({id: Number});
  const itemOld = phrasesUnitService.value.unitPhrases.find(value => value.id === id);
  const item = ref(itemOld ? Object.create(itemOld) as MUnitPhrase : phrasesUnitService.value.newUnitPhrase());

  const save = async () => {
    item.value.phrase = settingsService.value.autoCorrectInput(item.value.phrase);
    await (item.value.id ? phrasesUnitService.value.update(item.value) : await phrasesUnitService.value.create(item.value));
    showDialog.value = false;
  };
</script>

<style>
  /*@import '../../assets/common.css';*/
</style>
