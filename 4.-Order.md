Using `addCoupon()` is optional. It is not enforced.
User can still choose to add coupon using `$order->coupons()->save($coupon)` on their front-end.
This will allow flexibility.

However, if you add an order via Redminportal interface, `addCoupon()` will be used. This is to ensure the discount calculated is accurate.