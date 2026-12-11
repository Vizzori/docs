# Reservation

Budget that sluice holds before it sends a request to a model provider: the input plus the largest
possible output, at the highest applicable price.

sluice writes the reservation to its budget store first. If it cannot (the budget is exhausted, or
the store is down) the request is refused and nothing reaches the provider. After the answer, the
real cost replaces the reservation. A limit on parallel requests is a separate lease, not money, so
a restart frees it.
