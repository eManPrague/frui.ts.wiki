<img src="https://github.com/eManPrague/frui.ts/raw/develop/logomanual/color/fruits_logo_horizontal_color.svg" alt="logo" height="100" />

Frui.ts is a frontend framework using [MVVM](https://en.wikipedia.org/wiki/Model-view-viewmodel) design pattern for clean separation of concerns and long-term maintainability.

Frui.ts is family of indenpendent packages witch toghether creates full MVVM framework. Packages could be also used alone, or some parts could be replaced by another library of your choise.

<div align="center">
<img src="https://i.ibb.co/PGQH0nd/Friu-ts-packages-structure.png" alt="Friu-ts-packages-structure" border="0">
</div>

It allows **ViewModel-first** approach, which enables automated testing of complex workflows on the ViewModel level with no need to simulate actual user interaction with the UI.

This framework is designed to support both small and large applications with SOLID codebase. It is built on top of the [React](https://reactjs.org/) library, using [MobX](https://mobx.js.org/) and written in the modern TypeScript language.

# Why should you use Frui.ts?

Because you can write this:

`model.ts` - define your model or entities, define validation rules

```ts
interface ICustomer {
  id: number;
  firstName: string;
  lastName: string;
  categoryId: number;
}

const CustomerValidationRules = {
  firstName: { maxLength: 35 },
  lastName: { required: true, maxLength: 35 },
  categoryId: { required: true },
};
```

`viewModel.ts` - write only the code that actually makes sense

```ts
class CustomerViewModel {
  categories = [
    { id: 1, name: "Premium" },
    { id: 2, name: "Standard" },
  ];

  @observable customer: ICustomer;

  constructor(private customerId, private repository: ICustomersRepository) {}

  async onInitialize() {
    this.customer = await this.repository.loadCustomer(this.customerId);
    attachAutomaticValidator(this.customer, CustomerValidationRules);
  }

  get canSave() {
    return isValid(this.customer);
  }

  @action.bound
  async save() {
    await this.repository.updateCustomer(this.customerId, this.customer);
  }
}
```

`view.tsx` - declare how the VM should be presented

```tsx
const customerView: ViewComponent<CustomerViewModel> = observer(({ vm }) => (
  <form onSubmit={preventDefault(vm.submit)}>
    {/* Note the two-way binding here, autocomplete works for 'target' and 'property' properties */}
    <Input target={vm.customer} property="firstName" label="First name" />
    <Input target={vm.customer} property="lastName" label="Last name" />
    <Select
      target={vm.customer}
      property="categoryId"
      label="Category"
      items={vm.categories}
      keyProperty="id"
      textProperty="name"
      mode="key"
    />

    {/* The button will be enabled/disabled as the input values change */}
    <Button type="submit" disabled={!vm.canSave}>
      Save
    </Button>
  </form>
));

registerView(customerView, CustomerViewModel);
```

## Examples

- [Simple TODO list](examples/simpletodolist/README.md)
- [Complex application](examples/complexdemo/README.md)
