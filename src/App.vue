<script setup>
  import { ref } from "vue";
  const note = ref("");
  const overlay = ref(false);
  const notes = ref([]);

  function addnote() {
    notes.value.push(note.value);
    note.value = "";
    console.log(notes.value);
    overlay.value = false;
  }

</script>

<template>
<main>
  <div>
    
    <textarea v-model="note" v-if="overlay" name="note" id="note" cols="30" rows="10">
      this is a note.
    </textarea>
  </div>

  <button @click="overlay=!overlay">
    toggle overlay
  </button>

  <button @click="addnote">
    addnote
  </button>


  <!-- <div v-if="overlay">
    <h1>
      overlay.
    </h1>
  </div> -->

  <div v-for="note in notes" class="card">
    <h2>
      {{ note || "Default Title" }}
    </h2>
    <p>
      
    </p>

  </div>
</main>
</template>

<style>
  .card {
    padding: 1rem;
    border: 1px solid #ccc;
    border-radius: 8px;
    box-shadow: 2px 2px 12px rgba(0, 0, 0, 0.1);
    max-width: 400px;
    margin: 2rem auto;
    background-color: #f9f9f9;
    color: #222;
  }
</style>
