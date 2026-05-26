<script setup lang="ts">
import { ref } from "vue";
import "nve-designsystem/components/nve-input/nve-input.component.js";
import "nve-designsystem/components/nve-button/nve-button.component.js";
import "nve-designsystem/components/nve-textarea/nve-textarea.component.js";
import "nve-designsystem/components/nve-combobox/nve-combobox.component.js";
import "nve-designsystem/components/nve-checkbox/nve-checkbox.component.js";
import "nve-designsystem/components/nve-checkbox-group/nve-checkbox-group.component.js";
import "nve-designsystem/components/nve-radio/nve-radio.component.js";
import "nve-designsystem/components/nve-radio-group/nve-radio-group.component.js";
import hljs from "highlight.js/lib/core";
import typescript from "highlight.js/lib/languages/typescript";
import {
  validateFormSimple,
  rules,
} from "nve-designsystem/validation/validateForm.js";

hljs.registerLanguage("typescript", typescript);

/*
Snakk litt om valdiation model i ds. Alle skjema komponenter ma ha validate metode 
(og kanskje ogsa resetValidation - dette skal vi prate om senere).

validation metoden skal returnere 
isValid: boolean;
invalidFields: INveFormComponent[];
firstInvalidField?: INveFormComponent;

Nevn at rules skal ikke vare en attribute so kun property slik at vi kan sende metoder ellers blir de gjort om til string og dette vil vi ikke ha.

Function based validation (similar to Quasar validation)
Method som skal returnere boolsk verdi, sa alle metoder man skriver ma vaere boolske. Hvis den returnerer false far men error melding i stedet.

rules = [
  (value) => value.trim() !== '' || 'This field is required',
  (value) => value.trim().length >= 40 || 'Must be at least 40 characters',
]

skal fungere pa alle 

*/

const saksbehandler = ref("");
const tiltakstittel = ref("");
const departmentOptions = [
  {
    value: "nye-kraftledninger",
    label: "Bygge nye kraftledninger (høyspente og lavspente)",
  },
  {
    value: "tekniske-endringer",
    label:
      "Endringer av anlegg til nye tekniske spesifikasjoner ut over anleggskonsesjonen",
  },
  {
    value: "overta-drift",
    label:
      "Overta drift av elektriske anlegg (høyspente anlegg og lavspente fordelingsanlegg)",
  },
  {
    value: "riving",
    label: "Riving av anlegg med anleggskonsesjon",
  },
  {
    value: "ekspropriasjon",
    label:
      "Bygge anlegg og tiltak som medfører behov for ekspropriasjonstillatelse",
  },
  {
    value: "vesentlige-virkninger-ledning",
    label:
      "Endring av ledningsanlegg med vesentlig økte virkninger for allmenne og private interesser",
  },
  {
    value: "terrenginngrep",
    label:
      "Terrenginngrep som kan gi vesentlige virkninger for allmenne og private interesser",
  },
  {
    value: "midlertidig-omlegging",
    label:
      "Midlertidig omlegging av ledninger utenfor eksisterende rydde- og byggeforbudsbeltet",
  },
];

const codeSnippet = hljs.highlight(
  `import { validateForm } from "nve-designsystem/validation/validateForm.js";

  const onSubmit = (e: Event) => {
  const form = e.currentTarget;
  if (!(form instanceof HTMLFormElement)) return;

  const result = validateForm(form);
  if (!result.isValid && result.firstInvalidField) {
    result.firstInvalidField.focus();
  }
  console.log("Validation result:", result);

  <form @submit.prevent="onSubmit">
    <nve-input
      label="Saksbehandlers navn"
      v-model="formState.saksbehandler.value"
      :validationRulesSimple="[
        (value: string) => value.trim() !== '' || 'Oppgi saksbehandlers navn',
      ]"
    ></nve-input>

    <nve-button type="submit" variant="primary">Submit form</nve-button>
  </form>
};
`,
  { language: "typescript" },
).value;

const onSubmit = (e: Event) => {
  const form = e.currentTarget;
  if (!(form instanceof HTMLFormElement)) return;

  const result = validateFormSimple(form);
  if (!result.isValid && result.firstInvalidField) {
    result.firstInvalidField.focus();
  }

  console.log("Validation result:", result);
};
</script>

<template>
  <section class="section">
    <pre class="code-snippet"><code v-html="codeSnippet"></code></pre>

    <form @submit.prevent="onSubmit">
      <nve-input
        label="Saksbehandlers navn"
        v-model="saksbehandler"
        :validationRulesSimple="[
          (value: string) => value.trim() !== '' || 'Oppgi saksbehandlers navn',
        ]"
      ></nve-input>

      <nve-button type="submit" variant="primary">Send skjema</nve-button>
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
  height: 100vh;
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
}
</style>
