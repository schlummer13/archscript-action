# Example

This block is the source. The action draws the diagram below it.

```archscript
project Shop

element actor "Customer" as customer

boundary Backend {
  element service "Order Service" as orders {
    tech "Rust"
    owner "Team Checkout"
  }
  element database "Orders DB" as db {
    tech "PostgreSQL"
  }
  element queue "Order Events" as events {
    tech "Kafka"
  }
}

relation customer -> orders : buys
relation orders -> db : SQL
relation orders -> events : publishes
```

<!-- archscript:start -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="diagrams/examples-readme-1-dark.svg">
  <img alt="Architecture diagram" src="diagrams/examples-readme-1.svg">
</picture>
<!-- archscript:end -->
