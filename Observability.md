> If you can understand any bizarre or novel state without needing to ship new code, you have observability. -- Observability Engineering

We use [OpenTelemetry](https://opentelemetry.io/docs/what-is-opentelemetry/) to generate, collect and export telemetry data (metrics, logs and traces). OpenTelemetry, also known as OTel for short, is a vendor-neutral, open-source observability framework. As an industry-standard, it's natively supported by a number of vendors, and currently at the moment we export this telemetry data to [Honeycomb](https://www.honeycomb.io/), our choice for a commercial observability back-end.

[RFC](https://github.com/cbgradschool/proximity-service/discussions/22)

