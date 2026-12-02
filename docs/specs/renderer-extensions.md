# Renderer extensions — EXTEND

Host-provided visual implementations, compatibility, validation, and accessible generic fallbacks. Part of the [Specifications corpus](_index.md).

## User-observable behaviours

### EXTEND-001 — Extension failure retains product behaviour

An unavailable or invalid Fabric renderer MUST retain generic labelled bounds. An unavailable or invalid Overlay renderer MUST produce a deterministic labelled placeholder. Fallback content MUST be accessible and MUST NOT remove Canvas-owned geometry, selection, pointer behaviour, or editing frames.

_Conformance:_ conforming

_Verify:_ Run `bun run test --filter=@infoschematics/view-canvas`, then configure a Fabric renderer that does not exist and one that throws on its properties: the Fabric must keep generic labelled bounds, and an Overlay in the same state must produce the same labelled placeholder on every run. Tab to the fallback and confirm it carries an accessible name, then compare its geometry, selection, pointer behaviour, and editing frame against the same element with a working renderer — none may be lost to the fallback.

_Evidence:_ `packages/view-canvas/src/renderers.test.tsx` covers inferred definition types, immutable snapshots, diagnostics, resolution and server rendering; `packages/view-canvas/src/Canvas.test.tsx` covers validated implementations and labelled fallbacks without losing interaction geometry.

### EXTEND-002 — Renderer compatibility is explicit

Renderer keys MUST be treated as durable authored identifiers, and an authored reference MUST select a positive integer property-schema version. A scalar compatibility reference MUST request version `1`. A backwards-compatible validator change MAY retain its key and version; an incompatible property change MAY use a new version under the same stable key.

The registry MAY expose several versions for one key. Resolution MUST select the exact requested key-and-version pair and MUST NOT silently negotiate, fall forward, or choose another available version.

Shared SVG definitions and Scope icons MAY remain unversioned host-level support because authored renderer properties do not select their implementation contract directly.

Identifiers inside a host-supplied shared SVG `Definitions` component are the host's own namespace. Canvas renders that component into its own `defs` and MUST NOT rewrite identifiers it did not author. A renderer scopes only the definitions it authors itself, so a host that mounts several Canvases and supplies shared definitions owns keeping those identifiers distinct across them.

_Conformance:_ conforming

_Verify:_ `packages/domain-core/src/authoring.test.ts` covers reference normalisation and `packages/view-canvas/src/renderers.test.tsx` covers exact version selection and mismatch diagnostics.

_Evidence:_ canonical authoring emits explicit references, and the shared Canvas resolver selects version `1` and `2` definitions registered under one key.

### EXTEND-003 — Fabrics retain a generic fallback

Every visible authored Fabric MUST render independently. A configured renderer receives the Fabric and its effective edited bounds; an absent or unknown renderer key MUST use the generic bounds-driven Fabric rendering rather than coupling visibility to another Fabric or known key.

_Conformance:_ conforming

_Verify:_ Run `bun run test --filter=@infoschematics/view-canvas`, then render a document whose Fabrics include one with a configured renderer, one with an unknown key, and one with no key at all. Each must appear on its own: the unknown and absent keys fall back to generic bounds-driven rendering, and hiding or breaking one Fabric must leave the others rendered. Confirm a configured renderer receives the Fabric's effective edited bounds rather than its authored ones by dragging it first.

_Evidence:_ renderer and Canvas integration tests under `packages/view-canvas/src/` cover configured, unknown, unsupported and invalid Fabric renderers.

### EXTEND-004 — Sequence Overlays resolve through authored data

A Sequence Scene Overlay reference MUST resolve to an Overlay in the serialisable Infoschematic definition before Studio invokes the matching host renderer. An unresolved reference MUST NOT be treated as a renderer key or produce embedded fallback narrative.

_Conformance:_ conforming

_Verify:_ Run `bun run test --filter=@infoschematics/view-canvas`, then give a Sequence Scene an Overlay reference that matches no Overlay in the authored definition: Studio must not invoke a host renderer for it, must not read the reference as a renderer key, and must not narrate a fallback of its own. Repeat with a reference that does resolve and confirm the matching host renderer is invoked with the authored Overlay.

_Evidence:_ Canvas integration tests under `packages/view-canvas/src/` cover resolved and unresolved Sequence Scene Overlay references and accessible fallback rendering.

## Quality properties

### EXTEND-005 — The host supplies an immutable renderer registry

Canvas MUST accept renderer configuration as an optional application prop. The registry MUST be treated as immutable for the mounted application and MUST NOT be populated through a process-global registration API. Internal React context MAY distribute the supplied value. Fabric and Overlay components, property validators, diagnostic callbacks, shared SVG definitions, and Scope icons MUST remain outside `InfoschematicConfig`.

_Conformance:_ conforming

_Verify:_ Read the renderer configuration prop in `packages/view-canvas/src/Canvas.tsx` and its distribution in `packages/view-canvas/src/renderers.tsx`: the registry arrives as a prop, and no exported function lets a caller register a renderer after mount. Mutate the object a host passed in and confirm the mounted application does not see the change. Then read `InfoschematicConfig` and confirm Fabric and Overlay components, property validators, diagnostic callbacks, shared SVG definitions, and Scope icons are all absent from it.

_Evidence:_ the renderer contract in `packages/view-canvas/src/renderer-contract.ts`, the context that distributes it in `packages/view-canvas/src/renderers.tsx`, and the `renderers` prop in `packages/view-canvas/src/Canvas.tsx`.

### EXTEND-006 — Renderer definitions are versioned and validated

Each Fabric, Overlay, or Callout renderer definition MUST bind one stable authored key and positive schema version to a runtime property validator and React implementation. Canvas MUST validate authored properties before invoking that implementation. An unknown key, unregistered requested version, or invalid property value MUST select the relevant fallback and MUST emit a structured diagnostic when the host supplies a diagnostic callback. A duplicate key-and-version definition MUST be rejected deterministically and reported through the same callback.

The diagnostic MUST identify the problem kind, key, and requested schema version without requiring the Audience to inspect console output. Diagnostic reporting MUST NOT make rendering throw. The first definition for a duplicate key-and-version pair MUST win.

_Conformance:_ conforming

_Verify:_ `packages/view-canvas/src/renderers.test.tsx` covers immutable definitions, duplicate pairs, scalar version-one compatibility, exact version selection, mismatch diagnostics, property validation, and server rendering.

_Evidence:_ `defineInfoschematicRenderers` and `resolveInfoschematicRenderer` in `packages/view-canvas/src/renderers.tsx`, exercised by `packages/view-canvas/src/renderers.test.tsx`.

### EXTEND-007 — Hosts supply visual implementations

Studio MUST accept host-owned renderer configuration separately from `InfoschematicConfig` and pass it through the lower View contracts. Fabric, Overlay, Callout, shared SVG definition and Scope icon implementations MUST NOT be stored in authored configuration or imported from a host's particular realisation by the reusable package. The standard catalogue `EXTEND-008` describes is not such an import: it is the product's own, it is reached only where the host collection answers nothing, and a host registration for the same key always beats it. Studio MUST NOT create a second renderer registry contract alongside Canvas and Present.

_Conformance:_ conforming

_Verify:_ Read Studio's public surface in `packages/view-studio/src/index.ts`: renderer configuration is its own prop, separate from `InfoschematicConfig`, and it is passed down to the Canvas and Present contracts rather than re-declared. Falsified by a second registry type in Studio, by a Fabric, Overlay, Callout, shared SVG definition, or Scope icon implementation stored in authored configuration, or by a reusable package importing one host's particular realisation.

_Evidence:_ compatibility exports in `packages/view-studio/src/index.ts`; the owning registry and context are in `packages/view-canvas/src/renderers.tsx`.

### EXTEND-008 — The product offers a standard catalogue it does not impose

The product MUST offer a standard catalogue of named Fabric and Overlay treatments, and MUST publish its keys so consumers enumerate the catalogue rather than restate it. Resolution MUST consult the host collection first: a host definition under a standard key and requested version MUST win, and the catalogue MUST be reached only where the host collection answers nothing. Resolving to the catalogue MUST NOT report a diagnostic, because nothing is wrong.

Every standard key MUST draw in the interactive Canvas and in a static rendering, from one stated description rather than one realisation per renderer. A standard key requested at a version the catalogue does not offer MUST report an unsupported version rather than an unknown key, and MUST fall back as `EXTEND-001` requires.

_Conformance:_ conforming

_Verify:_ Register a Fabric renderer under a standard key, and confirm the host's component is the one that draws; remove that registration and confirm the same document draws the catalogue's treatment with no diagnostic reported. Ask for a standard key at a version the catalogue does not offer and read the diagnostic kind: an author told the key is unknown goes looking for a host registration that was never the problem. Then render one document naming every standard key through both renderers and compare them piece by piece, because a key that draws in one renderer only is the defect this requirement exists for.

_Evidence:_ `standardArtwork` in `packages/view-model/src/standard-artwork.ts` states each piece once as geometry and paint roles; `standardFabricRenderers` in `packages/view-canvas/src/standard-renderers.tsx` and `artworkPrimitives` in `packages/render-svg/src/index.ts` are the two walks of it; `standardFallback` in `packages/view-canvas/src/renderers.tsx` keeps host registrations first; `scripts/visual-treatment-parity.test.ts` compares the two drawings key by key.
