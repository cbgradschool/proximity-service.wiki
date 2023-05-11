> If you can understand any bizarre or novel state without needing to ship new code, you have observability. -- Observability Engineering

We use [OpenTelemetry]() to generate, collect and export telemetry data (metrics, logs and traces). OpenTelemetry, also known as OTel for short, is a vendor-neutral, open-source observability framework. As an industry-standard, it is natively supported by a number of vendors, and currently at the moment we export this telemetry data to [Honeycomb](), our commercial observability back-end.
