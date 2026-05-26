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
import xml from "highlight.js/lib/languages/xml";
import {
  validateFormWithHelpers,
  rules,
} from "nve-designsystem/validation/validateForm.js";

hljs.registerLanguage("typescript", typescript);
hljs.registerLanguage("xml", xml);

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

const onSubmit = (e: Event) => {
  const form = e.currentTarget;
  if (!(form instanceof HTMLFormElement)) return;

  const result = validateFormWithHelpers(form);
  if (!result.isValid && result.firstInvalidField) {
    result.firstInvalidField.focus();
  }

  console.log("Validation result:", result);
};

const codeSnippet = hljs.highlight(
  [
    '<script setup lang="ts">',
    'const saksbehandler = ref("");',
    "const forhold = ref<string[]>([]);",
    "<\/script>",
    "",
    "<template>",
    "<nve-input",
    '  label="Saksbehandlers navn"',
    '  v-model="saksbehandler"',
    '  :validationRules="[',
    "    rules.required('Oppgi saksbehandlers navn'),",
    "    rules.minLength(10, 'Navnet må være minst 10 tegn'),",
    "    rules.custom((value) => value.includes('a'), 'Navnet må inneholde a')",
    '  ]"',
    "></nve-input>",
    "",
    "<nve-checkbox-group",
    '  label="Hvilke forhold berøres av tiltaket?"',
    '  :validationRules="[',
    "    rules.required('Velg minst ett forhold'),",
    "    rules.maxLength(2, 'Velg maks to forhold'),",
    '  ]"',
    ">",
    '  <nve-checkbox value="arealbruk">Ny arealbruk</nve-checkbox>',
    '  <nve-checkbox value="visuelle-virkninger">Visuelle virkninger</nve-checkbox>',
    '  <nve-checkbox value="terrenginngrep">Terrenginngrep</nve-checkbox>',
    '  <nve-checkbox value="ekspropriasjon">Ekspropriasjon</nve-checkbox>',
    '  <nve-checkbox value="natur-og-miljo">Natur- og miljøinteresser</nve-checkbox>',
    '  <nve-checkbox value="private-interesser">Private interesser</nve-checkbox>',
    "</nve-checkbox-group>",
    "</template>",
  ].join("\n"),
  { language: "xml" },
).value;
</script>

<template>
  <section class="section">
    <pre class="code-snippet"><code v-html="codeSnippet"></code></pre>

    <form @submit.prevent="onSubmit">
      <nve-input
        label="Saksbehandlers navn"
        v-model="saksbehandler"
        :validationRulesWithHelpers="[
          rules.required('Oppgi saksbehandlers navn'),
          rules.minLength(10, 'Navnet må være minst 10 tegn'),
          rules.custom(
            (value: string) => value.includes('a'),
            'Navnet må inneholde a',
          ),
        ]"
      ></nve-input>

      <nve-checkbox-group
        label="Hvilke forhold berøres av tiltaket?"
        :validationRulesWithHelpers="[
          rules.required('Velg minst ett forhold'),
          rules.maxLength(2, 'Velg maks to forhold'),
        ]"
      >
        <nve-checkbox value="arealbruk">Ny arealbruk</nve-checkbox>
        <nve-checkbox value="visuelle-virkninger"
          >Visuelle virkninger</nve-checkbox
        >
        <nve-checkbox value="terrenginngrep">Terrenginngrep</nve-checkbox>
        <nve-checkbox value="ekspropriasjon">Ekspropriasjon</nve-checkbox>
        <nve-checkbox value="natur-og-miljo"
          >Natur- og miljøinteresser</nve-checkbox
        >
        <nve-checkbox value="private-interesser"
          >Private interesser</nve-checkbox
        >
      </nve-checkbox-group>
      <!--
    <nve-input
      label="Anleggsnavn eller tiltakstittel"
      v-model="tiltakstittel"
      :validationRulesSimple="[
        (value: string) => value.trim() !== '' || 'Oppgi navn på tiltaket',
      ]"
    ></nve-input>

    <nve-combobox
      label="Hvilket tiltak gjelder søknaden?"
      placeholder="Velg tiltakstype"
      :options="departmentOptions"
      :validationRulesSimple="[
        (value: string[]) => value.length > 0 || 'Velg et tiltak',
      ]"
    ></nve-combobox>

    <nve-checkbox-group
      label="Hvilke forhold berøres av tiltaket?"
      :validationRulesSimple="[
        (value: string[]) => value.length > 0 || 'Velg minst ett forhold',
      ]"
    >
      <nve-checkbox value="arealbruk">Ny arealbruk</nve-checkbox>
      <nve-checkbox value="visuelle-virkninger"
        >Visuelle virkninger</nve-checkbox
      >
      <nve-checkbox value="terrenginngrep">Terrenginngrep</nve-checkbox>
      <nve-checkbox value="ekspropriasjon">Ekspropriasjon</nve-checkbox>
      <nve-checkbox value="natur-og-miljo"
        >Natur- og miljøinteresser</nve-checkbox
      >
      <nve-checkbox value="private-interesser">Private interesser</nve-checkbox>
    </nve-checkbox-group>

    <nve-radio-group
      label="Er tiltaket midlertidig?"
      :validationRulesSimple="[
        (value: string[]) => value.length > 0 || 'Velg ja eller nei',
      ]"
    >
      <nve-radio value="ja">Ja</nve-radio>
      <nve-radio value="nei">Nei</nve-radio>
    </nve-radio-group>

    <nve-textarea
      label="Beskriv tiltaket"
      rows="7"
      :validationRulesSimple="[
        (value: string) => value.trim() !== '' || 'Oppgi navn på tiltaket',
        (value: string) =>
          value.trim().length >= 40 || 'Beskrivelsen må være minst 40 tegn',
      ]"
    ></nve-textarea>
-->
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
