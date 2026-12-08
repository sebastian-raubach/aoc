<template>
  <v-app>
    <v-main>
      <router-view />
    </v-main>
  </v-app>
</template>

<script lang="ts" setup>
  //
</script>

<style>
/* Light theme code surfaces */
:root[data-theme="light"] {
  --code-inline-bg: #D8E0D6;
  --code-inline-fg: #4A1535;
  --code-inline-border: #B6C2B4;

  --code-block-bg: #E2E8E0;
  --code-block-fg: #1E272E;
  --code-block-accent: #6D214F;
}

/* Dark theme code surfaces */
:root[data-theme="dark"] {
  --code-inline-bg: #1F2933;
  --code-inline-fg: #F3D1E2;
  --code-inline-border: #6D214F;

  --code-block-bg: #19222B;
  --code-block-fg: #E6ECEF;
  --code-block-accent: #B33771;
}

.mh-50 {
  max-height: 50vh;
  overflow-y: auto;
}

.markdown :not(pre) > code {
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

.markdown pre {
  background-color: var(--code-block-bg);
  color: var(--code-block-fg);
  border-left: 4px solid var(--code-block-accent);
  border-radius: 6px;
  padding: 1rem;
  overflow-x: auto;
}

.markdown pre code {
  background-color: transparent;
  color: inherit;
  border: 0;
  padding: 0;
}

ul {
  margin-left: 2em;
}
p {
  margin-top: 0;
  margin-bottom: 0.5rem;
}

pre {
  color: #FD7272;
  margin-top: 0;
  margin-bottom: 1rem;
  overflow: auto;
  -ms-overflow-style: scrollbar;
}

.markdown strong, .markdown b {
  font-weight: 500;
}

.v-theme--light strong, .v-theme--light b {
  font-weight: 400;
}

.v-theme--dark .markdown strong, .markdown b {
  text-shadow: 0 0 3px #ccc;
}

.v-theme--light .markdown strong, .markdown b {
  text-shadow: 0 0 2px #333;
}

.markdown pre strong, .markdown pre b {
  text-shadow: 0 0 3px #FD7272;
}

.v-theme--dark .markdown strong code, .v-theme--dark .markdown b code {
  font-weight: 800;
}

a {
  color: rgba(var(--v-theme-primary), var(--v-high-emphasis-opacity));
}
</style>
