# Dependency injection
Dependency injection is [common programming pattern](https://en.wikipedia.org/wiki/Dependency_injection) known from server applications. In Frui.ts we rely on the [Inversify](https://inversify.io/) library. 
Written code is almost dependation free, because we´re using [Generator](./Generator#inversify-configuration) which generates all declaration outside application code, inisde `DI registry`.


## Common usage
In Frui.ts is usefull to automatically creates ViewModels, Services and Repositories instances, and provide them to other ViewModels.

### Example
Inside ExampleScreen you depends on `ExampleRepository` which you need to get data from server.
````typescript
class ExampleScreen extends ScreenBase {
    constructor(repository: ExampleRepository) {
        super();
    }
    
    async fetchData() {
       const data = await this.repository.fetchItems();
    }
}
````

You just wrote the constructor and specify type of repository which you depends on.

To use repositories or services inside your code you just have run [inversify generetor](Generator.md) after contracutor updation to update Inversify declaration files. Thats all. 
Inversify do a rest. 


## Factory pattern
Sometimes you need to pass some other parameters to contructor which cannot be served by DI container.
Than comes handy to use Factory pattern

### Example

``````typescript
class DetailScreen {
    constructor(
        private item: DetailEntity, 
        private repository: ExampleRepository
    ) {}

    static Factory({container}: inversify.Context) {
        return (item: DetailEntity) => {
            return new DetailScreen(item, container.get(ExampleRepository));
        }
    }
}
``````

When you want to inject factory do following

````typescript
class ListScreen extends ConductorOneChildActive {
    constructor(private detailScreenFactory: ReturnType<typeof DetailScreen.Factory>) {
        super();
    }
    
    onItemClick(item: DetailEntity) {
        this.tryActivateChild(this.detailScreenFactory(item));
    }
}
````