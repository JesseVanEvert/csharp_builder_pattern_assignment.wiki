* Builder: The interface that defines the steps to build the product.
* ConcreteBuilder: The actual implementation of the builder interface. It provides specific implementations of the steps to create the product.
* Product: The complex object that is being built.
* Director: The class that controls the construction process. It uses a builder to construct the object in a specific way, ensuring the proper sequence of steps.