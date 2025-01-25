stateDiagram-v2
    [*] --> Idle
    Idle --> OrderPlaced : Place Order
    OrderPlaced --> PaymentPending : Await Payment
    PaymentPending --> PaymentConfirmed : Process Payment
    PaymentConfirmed --> OrderProcessed : Prepare Order
    OrderProcessed --> Shipped : Ship Order
    Shipped --> Delivered : Deliver Order
    Delivered --> [*]
    OrderPlaced --> Cancelled : Cancel Order
    PaymentPending --> Cancelled : Cancel Order
    PaymentConfirmed --> Cancelled : Cancel Order
    OrderProcessed --> Cancelled : Cancel Order
    Shipped --> Cancelled : Cancel Order
    Cancelled --> [*]