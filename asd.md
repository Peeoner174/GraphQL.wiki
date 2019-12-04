GraphQL APIs only expose a single endpoint and the consumer of the API can specify precisely what data they need.

Next you’re going to add a Run Build Script phase to your Xcode project that executes apollo-codegen whenever you build, to ensure you always have an updated set of Swift models and queries.