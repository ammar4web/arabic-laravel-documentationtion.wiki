### ✅ Short Answer:

We use `new TicketResource(...)` because **Laravel Resources are not meant for dependency injection** like actions or services.

---

### 🔎 Why we don’t use dependency injection (DI) with `TicketResource`:

1. **Resources are not services**.  
    They are **wrappers around a single data item**, not reusable classes with methods.
    
2. **They need the data** when they are created.  
    So you pass the data directly:
    
    ```php
    return new TicketResource($ticket);
    ```
    
3. You cannot do this with DI:
    
    ```php
    public function store(TicketResource $resource) // ❌ This is wrong
    ```
    

---

### 🧠 Compare:

|Type|Example|Uses DI?|Why/Why Not|
|---|---|---|---|
|✅ **Action**|`StoreTicketAction`|✅ Yes|It’s a service that runs logic|
|✅ **Request**|`StoreTicketRequest`|✅ Yes|Laravel injects it automatically|
|✅ **Controller**|`TicketController`|✅ Yes|Managed by Laravel|
|❌ **Resource**|`TicketResource`|❌ No|Needs the actual data, not just a class|

---

### ✅ Tip: You can use collection too

```php
return TicketResource::collection($tickets);
```

This is also a static method, not dependency injection.
