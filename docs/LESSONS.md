# Lições aprendidas

Problemas relevantes já encontrados e como foram resolvidos. Leia antes de implementar algo relacionado.

Formato de cada entrada (mais recente no topo):

```md
## Título curto do problema

- **Status:** Resolvido | Pendente
- **Descrição:** o que aconteceu e por quê.
- **Resolução:** o que fazer.
```

---

## Lenis rola a página atrás de modais

- **Status:** Resolvido
- **Descrição:** o Reka UI trava o scroll com `overflow: hidden` no `body`, mas o Lenis ignora a trava e rola o fundo com o dialog aberto.
- **Resolução:** opção `prevent` em `src/boot/lenis.boot.ts`. Não remova; `allowNestedScroll` mantém o scroll interno dos overlays.

## Biome marca como não usado o que só aparece no `<template>`

- **Status:** Resolvido
- **Descrição:** sem suporte completo a Vue, um autofix pode apagar imports de componentes.
- **Resolução:** manter `html.experimentalFullSupportEnabled: true` no `biome.json`. Por ser experimental, revise o diff depois de `lint:fix`.

## Override do Biome substitui as opções de `noRestrictedImports`

- **Status:** Resolvido
- **Descrição:** o bloco de cada camada em `overrides` não herda os padrões globais (`@/` e `../`).
- **Resolução:** ao criar ou alterar um override, repetir os padrões globais dentro dele.

## Build falha em `CarouselContent.vue` (TS6133)

- **Status:** Pendente
- **Descrição:** o arquivo do registry do shadcn-vue usa `ref="carouselRef"` e o `vue-tsc`, com `noUnusedLocals`, acusa `carouselRef` como não usado. `bun run build` falha. Uma correção foi aplicada e depois o arquivo voltou ao original.
- **Resolução:** trocar por uma função de ref. Reaplicar caso o componente seja reinstalado.

```vue
<script setup lang="ts">
import type { ComponentPublicInstance } from 'vue'

const { carouselRef, orientation } = useCarousel()

function setCarouselRef(element: Element | ComponentPublicInstance | null): void {
  carouselRef.value = element instanceof HTMLElement ? element : undefined
}
</script>

<template>
  <div :ref="setCarouselRef">
</template>
```

## CSS de demonstração do Vite conflita com o tema

- **Status:** Pendente
- **Descrição:** `src/style.css` ainda tem os estilos do starter. `h1`/`h2` globais vencem as classes do Tailwind, `#app` centraliza o texto e limita a largura, o modo escuro do sistema troca `--accent` e `--border` sem trocar o fundo, e a fonte Inter é baixada mas não aplicada.
- **Resolução:** remover o CSS e o conteúdo de demonstração, mantendo só tokens e base do shadcn-vue, e definir `--font-sans` no `@theme`.

## `cn()` remove tokens de tipografia com prefixo `text-`

- **Status:** Resolvido (regra de nomenclatura)
- **Descrição:** `cn('text-title-sm', 'text-muted-foreground')` retorna só `text-muted-foreground`, porque o nome customizado é tratado como cor.
- **Resolução:** criar com `@utility` e sem o prefixo (`title-sm`, `body-sm`).

## Alias `@types` quebra o build (TS6137)

- **Status:** Resolvido (regra de nomenclatura)
- **Descrição:** o TypeScript reserva `@types/...` para pacotes de declaração.
- **Resolução:** usar o alias `@typings` para `src/types/`.

## `shadcn-vue add --all` não instala todas as dependências

- **Status:** Resolvido
- **Descrição:** `chart` e `calendar` importam pacotes que o CLI não adicionou ao `package.json`.
- **Resolução:** `bun add @unovis/vue @unovis/ts @internationalized/date`. Depois de adicionar componentes, rodar `bun run build`.

## Tailwind e alias `@` ausentes no Vite

- **Status:** Resolvido
- **Descrição:** o `vite.config.ts` não tinha o plugin `@tailwindcss/vite` nem o alias `@`; os componentes não eram estilizados nem resolvidos.
- **Resolução:** registrar `tailwindcss()` em `plugins`. Os aliases ficam em `tsconfig.paths.json`, lidos pelo Vite com `resolve.tsconfigPaths: true`; não os duplique em `resolve.alias`.
