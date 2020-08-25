# `postMessage()` APIs

- HTML:
  - [`MessagePort`](https://html.spec.whatwg.org/#dom-messageport-postmessage): `postMessage(message, transfer)`, `postMessage(message, { transfer })`
  - [`Window`](https://html.spec.whatwg.org/#dom-window-postmessage): `postMessage(message, targetOrigin, transfer)`, `postMessage(message, { transfer, targetOrigin })`
  - [`BroadcastChannel`](https://html.spec.whatwg.org/#dom-broadcastchannel-postmessage): `postMessage(message)`
  - [`DedicatedWorkerGlobalScope`](https://html.spec.whatwg.org/#dom-dedicatedworkerglobalscope-postmessage): `postMessage(message, transfer)`, `postMessage(message, { transfer })`
  - [`Worker`](https://html.spec.whatwg.org/#dom-worker-postmessage): `postMessage(message, transfer)`, `postMessage(message, { transfer })`
- Service Workers:
  - [`Client`](https://w3c.github.io/ServiceWorker/#client-postmessage): `postMessage(message, transfer)`, `postMessage(message, { transfer })`
  - [`ServiceWorker`](https://w3c.github.io/ServiceWorker/#service-worker-postmessage): `postMessage(message, transfer)`, `postMessage(message, { transfer })`
- Portals:
  - [`HTMLPortalElement`](https://wicg.github.io/portals/#dom-htmlportalelement-postmessage): `postMessage(message, { transfer })`
  - [`PortalHost`](https://wicg.github.io/portals/#dom-portalhost-postmessage): `postMessage(message, { transfer })`

# Custom Elements

Warning: this is no longer kept up-to-date.

Custom elements is a feature that, until recently, was developed as monkey patches onto various specifications. This page helps implementers get a consolidated view of how custom elements have changed the HTML Standard.

These are the affected sections:

- [Elements in the DOM](https://html.spec.whatwg.org/multipage/dom.html#elements-in-the-dom):
  - The `HTMLElement` constructor
  - The definition of "element interface"
- [Custom elements](https://html.spec.whatwg.org/multipage/scripting.html#custom-elements)
- [`Window`](https://html.spec.whatwg.org/multipage/browsers.html#window) got a new `customElements` attribute
- [Creating and inserting nodes: create an element for a token](https://html.spec.whatwg.org/multipage/syntax.html#create-an-element-for-the-token)
- [The XML syntax](https://html.spec.whatwg.org/multipage/xhtml.html#parsing-xhtml-documents) now mentions that "create an element for a token" must be used.
- Various places now use the "create an element" hook introduced to the DOM Standard for creating elements:
  - [`document.title`](https://html.spec.whatwg.org/multipage/dom.html#document.title)
  - [table-created](https://html.spec.whatwg.org/multipage/tables.html#table-created)
  - [`insertRow()`](https://html.spec.whatwg.org/multipage/tables.html#dom-table-insertrow)
  - [`insertCell()`](https://html.spec.whatwg.org/multipage/tables.html#dom-tr-insertcell)
  - [`Audio()` constructor](https://html.spec.whatwg.org/multipage/embedded-content.html#dom-audio)
  - [`Image()` constructor](https://html.spec.whatwg.org/multipage/embedded-content.html#dom-image)
  - [`Option()` constructor](https://html.spec.whatwg.org/multipage/forms.html#dom-option)
- All throughout the spec: `[CEReactions]` extended attributes are now present

All relevant commits can be found in [the list of pull requests tagged "topic: custom elements"](https://github.com/whatwg/html/pulls?q=is%3Apr+label%3A%22topic%3A+custom+elements%22).

You may also be interested in [similar information for changes to the DOM Standard](https://github.com/whatwg/dom/wiki).