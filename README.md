# Fawry E-Commerce Challenge (Java)

Console shopping-cart program written for the Fawry Quantum Internship Challenge (the challenge brief is included as a PDF). It models a small online store: products, a cart, a customer with a balance, shipping and a checkout receipt.

## How it works

- `Product` is abstract, with `isExpired()`, `isShippable()` and `getWeight()`; `PerishableProduct`, `NonPerishableShippableProduct` and `DigitalProduct` implement it.
- `ShippableItem` is the interface used for anything that needs shipping (name + weight).
- `Cart` holds `CartItem`s, refuses a quantity larger than the stock, blocks checkout if any product is expired, charges 15 per shipped unit, and prints a shipment notice and a receipt.
- `Customer` holds a balance and refuses payment it cannot cover.
- `Main` runs a demo checkout with cheese, biscuits, a TV and a scratch card.

## Tech stack

Java (plain `javac`, no build tool, no dependencies).

## How to run

```
javac *.java
java Main
```

The output is the printed shipment notice and checkout receipt.

## Screenshots

No screenshots are included in this repository yet.
