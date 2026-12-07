<p align="center">
  <img src="https://raw.githubusercontent.com/instanto-io/.github/main/profile/assets/instanto-mark.svg" width="72" height="72" alt="" />
</p>

**Java browser libraries for GWT and TeaVM.**

We port and maintain Java libraries that run in the browser. Each
project keeps its upstream package names and API shape, then adapts the source
for the compiler you use. Some build for both GWT and TeaVM from one source
tree; others target TeaVM only.

**Compiler labels:** **GWT 2.13.1** · **TeaVM** · **GWT 2.13.1 + TeaVM**

## Graphics and maps

- **[three4tea](https://github.com/instanto-io/three4tea)** — three.js r187 bindings. **TeaVM** · [Demo](https://instanto-io.github.io/three4tea/)
- **[Tealeaf](https://github.com/instanto-io/tealeaf)** — Leaflet 1.9.4 bindings. **GWT 2.13.1 + TeaVM** · [Demo](https://instanto-io.github.io/tealeaf/)

## Editors and UI

- **[AceTea](https://github.com/instanto-io/acetea)** — Ace 1.45.2 editor. **GWT 2.13.1 + TeaVM** · [Demo](https://instanto-io.github.io/acetea/)
- **[CodeMirror Java](https://github.com/instanto-io/codemirror-java)** — CodeMirror 6 editor. **GWT 2.13.1 + TeaVM** · [Demo](https://instanto-io.github.io/codemirror-java/)
- **[Tea DnD](https://github.com/instanto-io/tea-dnd)** — GWT-DnD for modern widgets. **GWT 2.13.1 + TeaVM** · [Demo](https://instanto-io.github.io/tea-dnd/)
- **[Bootstrap Widgets](https://github.com/instanto-io/bootstrap-widgets)** — Bootstrap 3 and 5 widgets. **GWT 2.13.1 + TeaVM** · [Demo](https://instanto-io.github.io/bootstrap-widgets/)
- **[Domino Tea](https://github.com/instanto-io/domino-tea)** — Domino UI widgets. **TeaVM** · [Demo](https://instanto-io.github.io/domino-tea/teavm/)
- **[Material Tea](https://github.com/instanto-io/material-tea)** — GWT Material Design widgets. **TeaVM** · [Demo](https://instanto-io.github.io/material-tea/)

## Charts

- **[Charba for TeaVM](https://github.com/instanto-io/charba-tea)** — Charba 6.5 core and Chart.js. **TeaVM**

## Testing

- **[Mockatcha](https://github.com/instanto-io/mockatcha)** — Mockito-style mocking and testing. **TeaVM**
- **[Webapp Testkit](https://github.com/instanto-io/webapp-testkit)** — browser testing from Java. **TeaVM**

## How the ports are built

The shared source adapters live in [teavm-compat](https://github.com/instanto-io/teavm-compat):
they turn GWT and JsInterop declarations into TeaVM JSO and provide the GWT
APIs the sources expect. [instanto-teavm](https://github.com/instanto-io/instanto-teavm)
supplies compiler configuration and upstream fixes, and
[instanto-poms](https://github.com/instanto-io/instanto-poms) holds the Maven
parents shared by the projects.

GWT projects compile the canonical sources directly. TeaVM projects run the
source adapter during their build, so package names and the Java API stay the
same. Libraries that build for both compilers are labelled with both compilers above.

## Other work

We also build:

- **[Sarto](https://sarto.instanto.io)** — foundational libraries for TeaVM and a distributed service framework. Sarto depends only on TeaVM and brings standard Java approaches to the platform. **TeaVM**
- **[Errai for GWT](https://github.com/instanto-io/errai-jakarta)** — the Errai 4/5 migration path, updated for GWT 2.13.1, Jakarta and WildFly 35. **GWT 2.13.1**
- **[Verrai](https://verrai.dev)** — Errai's model reimagined for TeaVM. **TeaVM**

## Status and licence

Most libraries are alpha snapshots. Each repository documents its coordinates,
verified compiler versions and known gaps. The ports are independent
implementations of their upstream projects; each repository carries the
upstream attribution and licence. Java code is Apache-2.0 unless the repository
says otherwise.

---

Built on [GWT](https://www.gwtproject.org/) and [TeaVM](https://teavm.org/) · [Sponsor us](https://github.com/sponsors/instanto-io)
