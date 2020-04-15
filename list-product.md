# List Products

## endpoint
    /product

## method
    GET

## success response
```
{
    status: 200,
    has_prev: False,
    has_next: True,
    products: [
        {
            id: 1,
            title: "Krudung Rabbani",
            description: "ini adalah deskripsi krudung rabbani",
            price: 55000,
            stok: 100,
            user: {
                fullname: "isnanda_admin",
                id: 1,
                phone_number: "0895410230483"
            },
            total_view: 0,
            total_review: 0,
            created_on: 1586957829
        }
    ],
    total: 1,
}
```