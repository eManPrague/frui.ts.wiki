Frui.ts is a set of tools and helpers you can use to simplify your job. It consist of several packages that you can use **separately**. Togheter they creates MVVM framework for build frontend web applications with no pain.

## View models

The working or business logic layer. In this point is no matter what you use for render. We recommend to use React, but door are open to use other frameworks like Vue.

- [Screens](https://github.com/eManPrague/frui.ts/tree/develop/packages/screens/README.md) - components for application structure, navigation, etc. For example, `ScreenBase`, `ConductorSingleChild`, `Busywatcher`, `Router`.
- [Data Screens](https://github.com/eManPrague/frui.ts/tree/develop/packages/datascreens/README.md) - base classes for data-focused applications. For example, `FilteredListViewModel`, `DetailViewModel`.

## Views

- [Views](https://github.com/eManPrague/frui.ts/tree/develop/packages/views/README.md) - components for binding UI to ViewModels. For example, `BindingComponent`, `View`.
- [Data](https://github.com/eManPrague/frui.ts/tree/develop/packages/data/README.md) - helper functions for rendering sorted and filtered data. For example, `IPagingFilter`, `pageChangedHandler`, `setSort`.
- [Data Views](https://github.com/eManPrague/frui.ts/tree/develop/packages/dataviews/README.md) - higher-order components for displaying data. For example, `DataTable`, `DataRepeater`.

## Data

- [API client](https://github.com/eManPrague/frui.ts/tree/develop/packages/apiclient/README.md) - abstraction over network calls and fluent request builder. For example, `FetchApiConnector`, `RestRequestBuilder`.

## Validation

- [Validation](https://github.com/eManPrague/frui.ts/tree/develop/packages/validation/README.md) - standalone solution for MobX-based entity validation.
- [Dirty checking](https://github.com/eManPrague/frui.ts/tree/develop/packages/dirtycheck/README.md) - standalone solution for MobX-based dirty check flags.

## Helpers

- [CRA template](https://github.com/eManPrague/frui.ts/tree/develop/packages/cra-template/README.md) - Create React App template
- [Generator](https://github.com/eManPrague/frui.ts/tree/develop/packages/generator/README.md) - code generator for saving time in typical scenarios.
- [Helpers](https://github.com/eManPrague/frui.ts/tree/develop/packages/helpers/README.md) - shared helper functions used on various places in Frui.ts. For example, `@bound`, `createMap`, `nameof`.

## UI components

- [Bootstrap](https://github.com/eManPrague/frui.ts/tree/develop/packages/bootstrap/README.md) - UI components suporting two-way binding based on [React Bootstrap](https://react-bootstrap.github.io/), For example, `Input`, `Select`, `Check`, `ValidationControlBase`.
- [HTML controls](https://github.com/eManPrague/frui.ts/tree/develop/packages/htmlcontrols/README.md) - UI components suporting two-way binding based on plain HTML controls. For example, `Textbox`, `Checkbox`.
