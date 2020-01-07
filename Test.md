In this article, I will describe some best practices helping to write more testable codes on the Frontend side

# Mock request / response to backends

## Objectif

Find a way so that you can test your frontend application as much as possible without connect to any backends (please disable network connection on your test machine!)

The Frontend development should stay independent from the Backend development in a way that the Frontend team can advance without waiting for the Backend team to finish the required backend service. 

## How to do that

* Frontend Developers will have to [simulate the responses of the backends](https://github.com/ctimmerm/axios-mock-adapter) that The frontend application expect to have. So that when we run the Frontend application, we can (more or less) "play" in the place where we want to test.

* If the frontend ask for something in backend which are not mocked and don't get any reply then The frontend application should also behave decently.

* If the backend service is too complex and too hard to simulate then, find a way to make some offline data which allow users to play with the application in offline mode

# Extract computation logic to outside plain javascript module

Find a way to extract complex logic computation to plain Javascript files / functions so that you can execute these logics from command line (without running the application).

You should be able to extract All the "computational codes" (logic which don't need for I/O or user interraction) to plain javascript function, and then you can test them independently from the application (and ofcourse you can  also re-use them in other applications, because they are just plain javascript function)

**UPDATE** By coincident (or because we've got the same philosophy to do things), VUE 3 has fully approved this practices by introducing the new [composition API](https://www.youtube.com/watch?v=6HUjDKVn0e0) which encourage developer to extract all the logic in components (data, methods, computed...) to plain javascript files..

# Classical way: Use a test library

https://afontcu.dev/frontend-testing-code-consumers/