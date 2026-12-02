# Semantic UI look, Base UI behaviour

Demo for [inveniosoftware/rfcs#116](https://github.com/inveniosoftware/rfcs/issues/116). It renders five
semantic-ui-react components (Dropdown, Popup, Tab, Accordion, Modal) from the same JSX and the same
Semantic UI 2.5 CSS: once with semantic-ui-react 3.0.0-beta.2, once with thin Base UI 1.9 wrappers
that take the same props.

Live page: https://mirekys.github.io/semantic-ui-base-ui-demo/

`index.html` is a single self-contained file. It loads React 18.3.1 and semantic-ui-react from
jsDelivr and its fonts from Google Fonts.
