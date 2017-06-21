The following component has three slots, `header`, `content`, and `footer`. By default, its
children will be added to the `content` slot, but the function takes two mapping parameters
and uses them to add specific related elements to the `header` or `footer` slots.

```js
import { component, slot, map, mappers, when, setState } from "@lynx-json/jsua-style";
 
function materialCard(mapHeader, mapFooter) {

  var innerHTML = `
    <div data-jsua-style-slot="header" role="presentation"></div>
    <div data-jsua-style-slot="content" role="presentation"></div>
    <div data-jsua-style-slot="footer" role="presentation"></div>
  `;

  return [
    component("material-card", innerHTML),
    slot("header", mapHeader),
    slot("footer", mapFooter),
    map(mappers.slot("header"), [
      header => header.style.backgroundColor = "#cccccc"
    ]),
    map(mappers.slot("footer"), [
      footer => header.style.backgroundColor = "#cccccc"
    ]),
    when("normal", el => el.style.display = "flex"),
    when("visibility", "hidden", el => el.style.display = "none"),
    setState("normal")
  ];
}

```

## Component Usage

```js
var card = document.createElement();
card.innerHTML = `
  <div data-lynx-hints="header container"></div>
  <div data-lynx-hints="text"></div>
  <div data-lynx-hints="text"></div>
  <div data-lynx-hints="text"></div>
  <div data-lynx-hints="footer container"></div>
`;

var mapHeader = mappers.realChildren("[data-lynx-hints~=header]");
var mapFooter = mappers.realChildren("[data-lynx-hints~=footer]");

query(card).each([
  materialCard(mapHeader, mapFooter),
  // modifications...
  map(mappers.slot("footer"), el => el.style.textAlign = "center")
]);

```