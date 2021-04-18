# Motivation

* In order to be able to develop our App efficiently we need proper modularization (on file level for such project size);
* In order to maintain testability we need to separate domain logic from infrastructure;
* In order to keep fun on development we will allow as much common-sense decision freedom and reduce the rules to the absolute minimum;

# Background
Most appropriate architecture will be [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) with several simplification and adaptions according to the project goals and size.    
You can check [Clean Architecture Tutorial for Android](https://www.raywenderlich.com/3595916-clean-architecture-tutorial-for-android-getting-started) for further inspiration.

# Layers
Original Clean Architecture defines several layers, but for this project we will reduce them to the following:
* Domain Layer - contains domain / business logic. This layer MUST<sup>1</sup> be independent of UI, Network and Framework, that is, you should be able to run it in a unit test;
* UI Layer - contains UI components. It SHALL be dependent on the Domain Layer and SHOULD NOT have direct communication with Data Layer.
* Data Layer - contains data storage and communication components. It SHALL exchange data with Domain Layer and SHOULD NOT have direct communication with UI Layer.



***

<sup>1</sup> The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://tools.ietf.org/html/rfc2119)