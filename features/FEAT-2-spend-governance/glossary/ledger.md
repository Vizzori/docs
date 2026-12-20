# Ledger

The part of sluice that turns what was spent into what people steer by: a [forecast](forecast.md)
for every pool, [anomaly](anomaly.md) alerts, threshold alerts and the closed monthly
[statements](statement.md). It runs as a process of its own and only reads money: it never reserves,
refuses or changes a limit, so a stopped ledger stops no request and lets none through.
