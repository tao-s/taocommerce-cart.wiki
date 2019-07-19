Cart Data Structure is based on [schema.org](https://schema.org/)

* [Product](https://schema.org/Product)
* [Order](https://schema.org/Order)
* [OrderAction](https://schema.org/OrderAction)

```json
{
    ID: [GID],
    CustomerID: [GID],
    CartItems[
        {
            Product:{//Product},
            Qty: 1
        },
    ]
}
```