<script setup lang="ts">
import { reactive } from "vue";
import "nve-designsystem/components/nve-input/nve-input.component.js";
import "nve-designsystem/components/nve-button/nve-button.component.js";
import hljs from "highlight.js/lib/core";
import typescript from "highlight.js/lib/languages/typescript";

hljs.registerLanguage("typescript", typescript);

const formState = reactive({
  saksbehandler: {
    value: "",
    isValid: true,
    errorMessage: "Oppgi saksbehandlers navn",
  },
  tiltakstittel: {
    value: "",
    isValid: true,
    errorMessage: "Oppgi navn på tiltaket",
  },
});

const toggleError = () => {
  formState.saksbehandler.isValid = !formState.saksbehandler.isValid;
  formState.tiltakstittel.isValid = !formState.tiltakstittel.isValid;
};

const codeSnippet = hljs.highlight(
  `const formState = reactive({
  saksbehandler: {
    value: "",
    isValid: true,
  },
  tiltakstittel: {
    value: "",
    isValid: true,
  },
});

<nve-input
      label="Saksbehandlers navn"
      v-model="formState.saksbehandler.value"
      :errorMessage="formState.saksbehandler.isValid ? '' : formState.saksbehandler.errorMessage">
</nve-input>

 <nve-input
      label="Anleggsnavn eller tiltakstittel"
      v-model="formState.tiltakstittel.value"
      :errorMessage="formState.tiltakstittel.isValid ? '' : formState.tiltakstittel.errorMessage">
</nve-input>
`,
  { language: "typescript" },
).value;
</script>

<template>
  <section class="section">
    <pre class="code-snippet"><code v-html="codeSnippet"></code></pre>

    <form>
      <nve-input
        label="Saksbehandlers navn"
        v-model="formState.saksbehandler.value"
        :errorMessage="
          formState.saksbehandler.isValid ? '' : 'Oppgi saksbehandlers navn'
        "
      ></nve-input>

      <nve-input
        label="Anleggsnavn eller tiltakstittel"
        v-model="formState.tiltakstittel.value"
        :errorMessage="
          formState.tiltakstittel.isValid ? '' : 'Oppgi navn på tiltaket'
        "
      ></nve-input>

      <div class="actions">
        <nve-button type="button" variant="primary" @click="toggleError"
          >Toggle error</nve-button
        >
      </div>
    </form>
  </section>
</template>

<style scoped>
form {
  display: flex;
  flex-direction: column;
  gap: 36px;
  align-items: stretch;
  background-color: white;
  padding: 1rem;
  width: 40%;
  box-sizing: border-box;
  border-radius: 1rem;
}

.actions {
  display: flex;
  gap: 12px;
}

.fieldset-wrapper {
  background-color: white;
  width: 100%;
  padding: 1rem;
  box-sizing: border-box;
  border-radius: 4px;
}

.code-snippet {
  margin: 0;
  padding: 1rem 1.25rem;
  overflow-x: auto;
  border-radius: 1rem;
  border: 1px solid rgb(133 103 69 / 22%);
  background: linear-gradient(180deg, rgb(34 31 31) 0%, rgb(22 21 24) 100%);
  color: rgb(242 236 228);
  font-size: 0.95rem;
  line-height: 1.6;
  box-shadow: inset 0 1px 0 rgb(255 255 255 / 5%);
  text-align: left;
  width: 60%;
}

.code-snippet code {
  display: block;
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
}

.code-snippet :deep(.hljs) {
  background: transparent;
  padding: 0;
}

.section {
  display: flex;
  width: 100%;
  gap: 1rem;
  height: 100vh;
}
</style>
