<template>
  <ChildComponent :msg="message" />
    <div>
    <h3>{{ message }}</h3>
  </div>
    <ChildComponent @updateMessage="handleMessage" />
  <p>Bericht van kindcomponent: {{ message }}</p>

   <div>
    <button @click="emitEvent">Verzend Bericht</button>
  </div>
</template>

<script setup>
import ChildComponent from './components/HelloWorld.vue';

const message = "Welkom in Vue 3!"

defineProps({
  message: String,
});

const message1 = ref('');

const handleMessage = (newMessage) => {
  message1.value = newMessage;
};
const emit = defineEmits(['updateMessage']);

const emitEvent = () => {
  emit('updateMessage', 'Nieuw bericht van het kindcomponent');
};
</script>
