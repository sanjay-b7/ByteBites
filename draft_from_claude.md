## UML Class Diagram

```mermaid
classDiagram
    class Customer {
        +int customerID
        +str name
        +list purchaseHistory
        +get_purchase_history() list
    }

    class FoodItem {
        +str name
        +float price
        +str category
        +float rating
    }

    class Menu {
        +list~FoodItem~ items
        +add_item(item: FoodItem) void
        +filter_by_category(category: str) list~FoodItem~
    }

    class Transaction {
        +Customer customer
        +list~FoodItem~ items
        +compute_total() float
    }

    Menu "1" o-- "many" FoodItem : contains
    Transaction "1" --> "1" Customer : belongs to
    Transaction "1" o-- "many" FoodItem : includes
```