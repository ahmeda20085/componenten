<script setup>
const props = defineProps({
  message: String
});

const emit = defineEmits(['updateMessage']);

const sendUpdate = () => {
  emit('updateMessage', 'Nieuw bericht van het kindcomponent');
};
</script>

<template>
  <div>
    <h2>Kindcomponent</h2>
    <p>Ontvangen bericht: {{ props.message }}</p>
    <button @click="sendUpdate">Update bericht</button>
  </div>
</template>
