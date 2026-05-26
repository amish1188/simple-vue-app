<script setup lang="ts">
import { computed } from "vue";
import hljs from "highlight.js/lib/core";
import typescript from "highlight.js/lib/languages/typescript";
import xml from "highlight.js/lib/languages/xml";
import "nve-designsystem/components/nve-button/nve-button.component.js";
import "nve-designsystem/components/nve-icon/nve-icon.component.js";

const props = defineProps<{
  slides: {
    id: string;
    eyebrow: string;
    title?: string;
    subtitle?: string;
  }[];
  currentSlideIndex: number;
}>();

const emit = defineEmits(["previous", "next"]);

hljs.registerLanguage("typescript", typescript);
hljs.registerLanguage("xml", xml);

const validationModelSnippet = hljs.highlight(
  `export interface INveFormComponent extends LitElement, INveComponent {
  validate(): boolean; // skal kjøre alle reglene som er sendt til komponenten
  errorMessage: string; // setter feilstaten og viser denne meldingen
  validationRules: Array<ValidationRules>; // array av enkle funksjonsbaserte regler
  resetValidation?(): void; // valgfritt for å tilbakestille validering
}`,
  { language: "typescript" },
).value;

const validationModeUsageSnippet = hljs.highlight(
  `@customElement('nve-input')
export default class NveInput extends LitElement implements INveFormComponent {
  @property({ type: String, reflect: true }) errorMessage?: string;
  @property({ attribute: false }) validationRules: Array<ValidationRules> = [];
    
  validate() {
    //kode
  }

  resetValidation() {
    //kode
  }
}`,
  { language: "typescript" },
).value;

const externalValidationSnippet = hljs.highlight(
  `<nve-input\n  label="Email"\n  :errorMessage="emailError"\n></nve-input>`,
  { language: "xml" },
).value;

const validationRuleSnippet = hljs.highlight(
  `type ValidationRules<T = unknown> = (value: T) => true | string;`,
  { language: "typescript" },
).value;

const validationRuleExampleSnippet = hljs.highlight(
  `<nve-input
  :validationRules="[
    (value: string) => value.trim() !== '' || 'Oppgi navn på tiltaket',
  ]"
></nve-input>

<nve-radio-group
  :validationRules="[
    (value: string[]) => value.length > 0 || 'Velg ja eller nei',
  ]"
></nve-radio-group>`,
  { language: "xml" },
).value;

const importGlobalValidateSnippet = hljs.highlight(
  `import { validateForm } from "nve-designsystem/validation/validateForm.js";`,
  { language: "typescript" },
).value;

const globalValidateReturnSnippet = hljs.highlight(
  `type ValidateFormResult = {
  isValid: boolean;
  invalidFields: INveFormComponent[]; // usikker om det trengs
  firstInvalidField?: INveFormComponent;
};`,
  { language: "typescript" },
).value;

const validationHelpersSnippet = hljs.highlight(
  `import {
  validateFormWithHelpers,
  rules,
} from "nve-designsystem/validation/validateForm.js";

 <nve-input
    label="Saksbehandlers navn"
    v-model="saksbehandler"
    :validationRulesWithHelpers="[
        rules.required('Oppgi saksbehandlers navn'),
        rules.minLength(40, 'Navnet må være minst 40 tegn'),
        rules.custom((value) => value.includes('a'), 'Navnet må inneholde a')
        ]">
</nve-input>
`,
  { language: "typescript" },
).value;

const activeSlide = computed(() => props.slides[props.currentSlideIndex]);
</script>

<template>
  <section class="slider" aria-label="Presentation slider">
    <nve-button aria-label="Previous slide" circle @click="emit('previous')">
      <nve-icon name="chevron_backward"></nve-icon>
    </nve-button>

    <article class="slide-panel">
      <p v-if="activeSlide.eyebrow" class="eyebrow">
        {{ activeSlide.eyebrow }}
      </p>

      <h1 v-if="activeSlide.title" class="title">
        {{ activeSlide.title }}
      </h1>
      <h2 v-if="activeSlide.subtitle" class="subtitle">
        {{ activeSlide.subtitle }}
      </h2>

      <div class="text-content">
        <template v-if="activeSlide.id === 'simple-rules'">
          <p>
            Vi jobber for tiden med å oppgradere valideringssystemet som brukes
            i designsystemet vårt.
          </p>

          <p>
            Som en del av dette arbeidet går vi bort fra native Constraint
            Validation og fokuserer i stedet på en mer fleksibel og
            rammeverksvennlig løsning som fungerer konsistent på tvers av
            prosjekter og teknologier.
          </p>

          <span>Den nye retningen er bygget rundt to hovedmål:</span>
          <ol>
            <li>
              <strong>
                Støtte prosjekter som allerede har sitt eget valideringssystem
              </strong>
            </li>

            <li>
              <strong>
                Tilby en lett funksjonsbasert validering for prosjekter som ikke
                har det
              </strong>
            </li>
          </ol>
        </template>

        <template v-if="activeSlide.id === 'validation-model'">
          <p>
            For å skape en konsistent valideringsopplevelse på tvers av alle
            skjemakomponenter introduserer vi en felles valideringsmodell i
            designsystemet.
          </p>

          <p>
            Alle skjemakomponenter som støtter validering implementerer et
            felles interface:
          </p>

          <pre
            class="code-snippet"
          ><code v-html="validationModelSnippet"></code></pre>
          <pre
            class="code-snippet"
          ><code v-html="validationModeUsageSnippet"></code></pre>
        </template>

        <template v-if="activeSlide.id === 'validate-global'">
          <p>
            I tillegg til lokal validering på komponentnivå vil designsystemet
            også tilby en global valideringshjelper som kan importeres direkte
            inn i prosjekter.
          </p>

          <p>
            Valideringshjelperen søker etter støttede skjemakomponenter og
            kjører automatisk validering på hver komponent.
          </p>

          <p>Skjemakomponenter som støttes:</p>

          <ul>
            <li>nve-input</li>
            <li>nve-textarea</li>
            <li>nve-radio-group</li>
            <li>nve-checkbox-group</li>
            <li>nve-combobox</li>
          </ul>

          <p>Metoden kan importeres slik:</p>
          <pre
            class="code-snippet"
          ><code v-html="importGlobalValidateSnippet"></code></pre>

          <p>Metoden returnerer:</p>
          <pre
            class="code-snippet"
          ><code v-html="globalValidateReturnSnippet"></code></pre>
        </template>

        <template v-else-if="activeSlide.id === 'error-message'">
          <p>
            <strong>INveFormComponent</strong> krever at hver skjemakomponent
            eksponerer en <strong>errorMessage</strong>-egenskap. Å sette denne
            egenskapen utløser feilstaten og viser den angitte meldingen.
          </p>
          <p>
            Dette gjør det mulig å kontrollere validering eksternt samtidig som
            man fortsatt bruker designsystemets innebygde visuelle
            tilbakemeldinger og tilgjengelighetsfunksjoner.
          </p>
          <pre
            class="code-snippet"
          ><code v-html="externalValidationSnippet"></code></pre>
        </template>

        <template v-else-if="activeSlide.id === 'simple-validation'">
          <p>
            Hver skjemakomponent vil også støtte en
            <strong>validationRules</strong>-egenskap.
          </p>
          <p>Denne egenskapen aksepterer et array av valideringsfunksjoner:</p>
          <pre
            class="code-snippet"
          ><code v-html="validationRuleSnippet"></code></pre>
          <p>
            Hver regel mottar komponentens verdi (value) og returnerer en boolsk
            verdi. Hvis verdien er false, mislykkes valideringen og komponenten
            vil vise den returnerte strengen som en feilmelding:
          </p>

          <pre
            class="code-snippet"
          ><code v-html="validationRuleExampleSnippet"></code></pre>
        </template>
        <template v-if="activeSlide.id === 'simple-validation-helper-rules'">
          <p>
            For å gjøre validerings-APIet enklere å bruke, og unngå gjentakelser
            på enkle valideringsregler, kan vi også tilby innebygde hjelpelinjer
            for vanlige valideringsbehov.
          </p>

          <p>
            Denne tilnærmingen vil imidlertid kreve en litt annen oppsett, der i
            stedet for å sende et array av funksjoner direkte til komponenten,
            vil vi importere et sett med hjelpelinjer fra designsystemet og
            bruke dem til å lage arrayet med valideringsregler.
          </p>

          <pre
            class="code-snippet"
          ><code v-html="validationHelpersSnippet"></code></pre>
          <br />
          <p>Vi kan bestemme hvilke hjelpemetoder skal inkluderes.</p>
        </template>
      </div>
    </article>

    <nve-button aria-label="Next slide" circle @click="emit('next')">
      <nve-icon name="chevron_forward"></nve-icon>
    </nve-button>
  </section>
</template>

<style scoped>
.slider {
  display: flex;
  align-items: stretch;
  gap: 1rem;
  width: 100%;
  min-height: 100vh;
  padding: 1.25rem;
  box-sizing: border-box;
}

.slide-panel {
  display: flex;
  flex: 1;
  flex-direction: column;
  gap: 1.5rem;
  min-height: 100%;
  padding: 4rem;
  border-radius: 1.5rem;
  background: linear-gradient(
    135deg,
    rgb(255 248 237) 0%,
    rgb(247 234 214) 100%
  );
  color: rgb(49 38 25);
  text-align: left;
  box-shadow: 0 24px 60px rgb(84 57 25 / 14%);
}

.eyebrow {
  margin: 0;
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
}

.title {
  margin: 0;
  max-width: 12ch;
  font-size: clamp(2.8rem, 6vw, 5.8rem);
  line-height: 0.95;
}

.subtitle {
  margin: 0;
  max-width: 28ch;
  font-size: clamp(1.45rem, 2.8vw, 2.4rem);
  line-height: 1.15;
  font-weight: 700;
}

.text-content {
  max-width: 52rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
  font-size: clamp(1.05rem, 2vw, 1.45rem);
  line-height: 1.65;
}

.text-content ul,
.text-content p,
.text-content ol {
  margin: 0;
}

.text-content ul {
  padding-left: 1.2em;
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
}

.code-snippet code {
  display: block;
  font-family: "SFMono-Regular", Consolas, "Liberation Mono", Menlo, monospace;
}

.code-snippet :deep(.hljs) {
  background: transparent;
  padding: 0;
}

.meta {
  margin: auto 0 0;
  font-size: 0.95rem;
  font-weight: 600;
  opacity: 0.72;
}

.slider > nve-button {
  align-self: center;
}

@media (max-width: 720px) {
  .slider {
    min-height: 100vh;
    padding: 0.75rem;
  }

  .title {
    max-width: none;
  }

  .subtitle {
    max-width: none;
  }
}
</style>
