<script setup>
import { ref } from 'vue';
import ChildComponent from './components/ChildComponent.vue';

const message = ref('Welkom in Vue 3!');

const handleUpdate = (newMessage) => {
  message.value = newMessage;
};
</script>

<template>
  <div>
    <h1>Oudercomponent</h1>
    <p>Bericht in ouder: {{ message }}</p>

    <ChildComponent
      :message="message"
      @updateMessage="handleUpdate"
    />
  </div>
</template>