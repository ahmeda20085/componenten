
<template>
  <div>
    <ChildComponent
      :msg="message"
      @updateMessage="handleMessage"
    />

    <h3>{{ message }}</h3>

    <p>Bericht van kindcomponent: {{ message1 }}</p>

    <button @click="emitEvent">
      Verzend Bericht
    </button>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ChildComponent from './components/HelloWorld.vue';

const message = "Welkom in Vue 3!";

const message1 = ref('');

const handleMessage = (newMessage) => {
  message1.value = newMessage;
};

const emit = defineEmits(['updateMessage']);

const emitEvent = () => {
  emit('updateMessage', 'Nieuw bericht van de parentcomponent');
};
</script>
