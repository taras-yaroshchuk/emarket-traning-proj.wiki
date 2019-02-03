Main task: connect to database from java.

1. Add and configure Spring Data dependency to the project
1. Create model for products table representation. Use Lombok for generating getters/setters/constructors. Read about [Builder pattern](https://habr.com/ru/post/244521/), add builder to your model via Lombok. Is it needed in this case? Why and why not.
1. Create repository class which will fetch products form database.
1. Create methods for fetching Products by name
1. Create service which will use product repository class from #3
1. Refactor returning of hardcoded products in ProductsController. Now it should use Service service class from #4
1. Also, create API for getting only names of all products "/products/names"

**Iteration expected result:home page now should show not hardcoded Product, but rows from DB.**