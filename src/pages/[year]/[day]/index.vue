<template>
  <v-container v-if="actualDay">
    <v-btn class="mb-3" :to="`../${year}`" variant="tonal"><template #prepend><v-icon><IBiChevronDoubleLeft /></v-icon></template> Back</v-btn>

    <div class="d-flex justify-space-between">
      <h1 class="text-h4">Year {{ year }} - Day {{ day }}</h1>
      <v-btn v-if="githubUrl" :href="githubUrl" target="_blank"><template #prepend><v-icon><IBiGithub /></v-icon></template> Code on GitHub</v-btn>
    </div>
    <h2 class="text-secondary">{{ actualDay.title }}</h2>
    <v-divider class="my-4" />

    <p>The original task description can be found on the official Advent of Code page: <a :href="aocUrl">{{ aocUrl }}</a></p>

    <v-row v-if="markdownSource && markdownSource.length === 2" class="mb-5">
      <v-col cols="12" md="6">
        <v-card subtitle="Description of task part one." title="Part 1">
          <v-card-actions>
            <v-btn
              :text="showPartOne ? 'Hide' : 'Show'"
              @click="showPartOne = !showPartOne"
            />
          </v-card-actions>

          <v-expand-transition>
            <div v-show="showPartOne">
              <v-divider />

              <v-card-text>
                <div class="markdown" v-html="markdownRenderer.render(markdownSource[0])" />
              </v-card-text>
            </div>
          </v-expand-transition>
        </v-card>
      </v-col>
      <v-col cols="12" md="6">
        <v-card subtitle="Description of task part two." title="Part 2">
          <v-card-actions>
            <v-btn
              :text="showPartTwo ? 'Hide' : 'Show'"
              @click="showPartTwo = !showPartTwo"
            />
          </v-card-actions>

          <v-expand-transition>
            <div v-show="showPartTwo">
              <v-divider />

              <v-card-text>
                <div class="markdown" v-html="markdownRenderer.render(markdownSource[1])" />
              </v-card-text>
            </div>
          </v-expand-transition>
        </v-card>
      </v-col>
    </v-row>

    <v-form class="mb-5" @submit.prevent="handleInput">
      <v-textarea v-model="input" class="task-input" label="Task input" />

      <v-btn color="primary" :disabled="!componentExists" type="submit"><template #prepend><v-icon><IBiPlayFill /></v-icon></template> Run</v-btn>

      <div v-if="actualDay.warnings && actualDay.warnings.length > 0" class="my-3">
        <p v-for="(warning, i) in actualDay.warnings" :key="`warning-${i}`" class="text-warning">{{ warning }}</p>
      </div>
    </v-form>

    <v-row>
      <v-col cols="12" md="6">
        <v-text-field
          v-if="partOne"
          label="Solution part 1"
          :model-value="partOne"
          readonly
          @focus="$event.target.select()"
        />
      </v-col>
      <v-col cols="12" md="6">
        <v-text-field
          v-if="partTwo"
          label="Solution part 2"
          :model-value="partTwo"
          readonly
          @focus="$event.target.select()"
        />
      </v-col>
    </v-row>

    <template v-if="componentExists">
      <component
        :is="currentDay"
        v-if="parsedInput && shouldRun"
        :input="parsedInput"
        @on-finished="handleResult"
      />
    </template>
    <v-card
      v-else-if="!actualDay.partOne && !actualDay.partTwo"
      title="Solution not found"
    >
      <template #subtitle>
        <span class="text-wrap">There is no solution for this task.</span>
      </template>
    </v-card>
    <MissingSolutionComponent v-else :day="day" :year="year" />
  </v-container>
</template>

<script lang="ts" setup>
  import { coreStore } from '@/stores/app'
  import { useRoute } from 'vue-router'
  import { Day, solvedDays } from '@/plugins/days'
  // @ts-ignore
  import MarkdownIt from 'markdown-it'
  import MissingSolutionComponent from '@/components/MissingSolutionComponent.vue'
  import { useTheme } from 'vuetify'

  const store = coreStore()
  const theme = useTheme()

  const markdownRenderer = new MarkdownIt({
    html: true,
    breaks: true,
  })

  watchEffect(() => {
    document.documentElement.setAttribute('data-theme', theme.global.name.value)
  })

  const route = useRoute()
  // @ts-ignore
  const year = ref<string>(route.params.year || '')
  // @ts-ignore
  const day = ref<string>(route.params.day || '')
  const input = ref<string>('')
  const markdownSource = ref<string[]>()
  const parsedInput = ref<string[] | undefined>()
  const partOne = ref<string | undefined>()
  const partTwo = ref<string | undefined>()
  const showPartOne = ref<boolean>(false)
  const showPartTwo = ref<boolean>(false)
  const componentExists = ref<boolean>(true)
  const shouldRun = ref<boolean>(false)

  const actualDay: ComputedRef<Day | undefined> = computed(() => {
    if (year.value && day.value) {
      const yearConfig = solvedDays.get(+year.value)
      if (yearConfig) {
        return yearConfig.days[(+day.value) - 1]
      } else {
        return undefined
      }
    } else {
      return undefined
    }
  })

  const handleInput = () => {
    shouldRun.value = false
    nextTick(() => {
      if (input.value) {
        // Split by newline
        parsedInput.value = input.value.split(/\r?\n/)
      } else {
        parsedInput.value = undefined
      }
      shouldRun.value = true
    })
  }

  const handleResult = (pOne: string, pTwo: string) => {
    // This is the response from the component
    partOne.value = pOne
    partTwo.value = pTwo
  }

  const checkComponentExists = () => {
    import(`@/components/${year.value}/D${day.value}.vue`)
      .catch(() => {
        componentExists.value = false
      })
  }

  const currentDay = computed(() => {
    // Load the component asynchronously based on year and day
    return defineAsyncComponent({
      loader: () => import(`@/components/${year.value}/D${day.value}.vue`),
      errorComponent: MissingSolutionComponent,
    })
  })

  const githubUrl = computed(() => {
    if (componentExists.value) {
      return `${store.githubRepo}blob/main/src/components/${year.value}/D${day.value}.vue`
    } else {
      return undefined
    }
  })

  const aocUrl = computed(() => `https://adventofcode.com/${year.value}/day/${day.value}`)

  const getDataFile = async () => {
    // Load the file asynchronously
    input.value = (await import(`@/assets/data/${year.value}/${day.value}.txt?raw`)).default
  }

  const getMarkdownFile = async () => {
    // Load the file asynchronously
    const parts = (await import(`@/assets/markdown/${year.value}/${day.value}.md?raw`)).default
    markdownSource.value = parts.split('[comment]: <> (PART 2)')
  }

  // When mounted, load the input file
  onMounted(() => {
    checkComponentExists()
    getDataFile()
    getMarkdownFile()
  })
</script>

<style>
.task-input textarea {
  font-family: monospace;
  white-space: pre;
  overflow: auto;
}
</style>

<style scoped>
.markdown :deep(:not(pre) > code) {
  background-color: var(--code-inline-bg);
  color: var(--code-inline-fg);
  border: 1px solid var(--code-inline-border);
  border-radius: 4px;
  /* Keep vertical padding light so it stays inside the line-height */
  padding: 0.05em 0.35em;
  line-height: inherit;
  /* Keeps border and background intact if an inline snippet wraps across lines */
  -webkit-box-decoration-break: clone;
  box-decoration-break: clone;
}

.markdown :deep(pre) {
  background-color: var(--code-block-bg);
  color: var(--code-block-fg);
  border-left: 4px solid var(--code-block-accent);
  border-radius: 6px;
  padding: 1rem;
  overflow-x: auto;
}

.markdown :deep(pre code) {
  background-color: transparent;
  color: inherit;
  border: 0;
  padding: 0;
}
</style>
